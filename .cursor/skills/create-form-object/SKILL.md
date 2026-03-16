---
name: create-form-object
description: Create a Form Object following Rails conventions. Use when asked to create a form, handle complex params, or manage multi-model saves with validation.
---

# Create Form Object

## When to Use

- Complex form submissions involving multiple models
- Custom validations beyond what a single model provides
- Handling file attachments alongside record creation/update
- Nested or transformed params before persisting

## File Location

- Standard: `app/forms/my_form.rb`
- Domain-namespaced: `app/forms/domain/my_form.rb`

## Base Class

Inherit from `BaseForm` (`app/forms/base_form.rb`). It provides:

- `save` — calls `validate!` then `persist!`, returns `true`/`false`
- `persist!` — abstract, MUST be implemented by subclass
- `validate_record` — delegates validation to an ActiveRecord model, copies errors
- `handle_attachments` — manages file attachments with position tracking
- ActiveModel modules: `Naming`, `Conversion`, `Validations`

Do NOT use the legacy pattern (directly including ActiveModel modules) for new forms.

## Template

```ruby
# frozen_string_literal: true

class ThingForm < BaseForm
  def initialize(thing, user, params)
    super()

    @thing = thing || Thing.new
    @user = user
    @params = params.except(:documents)
    @attachments_params = params[:documents]
  end

  private

  def persist!
    ActiveRecord::Base.transaction do
      @thing.assign_attributes(base_params)
      @thing.save!
      handle_attachments(
        attachments_params: @attachments_params,
        attachmentable: @thing.documents,
        allow_empty: true
      )
    end
  end

  def base_params
    @params.merge(user: @user)
  end
end
```

## Conventions

- Name ends with `Form` suffix
- Always call `super()` in `initialize`
- Separate attachment params from record params in `initialize`
- Implement `persist!` as a private method — this is where saves happen
- Use `validate_record` when you want model-level validations to surface as form errors:

```ruby
validate :validate_record

def initialize(record, params)
  super()
  @record = record  # BaseForm uses @record for validate_record
  @params = params
end

def base_params
  @params.slice(:name, :amount, :frequency)
end
```

- Wrap `persist!` in `ActiveRecord::Base.transaction` for multi-model writes
- Use `handle_attachments` for file uploads (Refile or ActiveStorage)
- Call services from `persist!` when needed (e.g., `SomeService.call(...)`)

## Usage in Controllers

```ruby
form = ThingForm.new(thing, current_user, thing_params)
if form.save
  render json: thing, serializer: ThingSerializer
else
  render json: { errors: form.errors }, status: :unprocessable_entity
end
```

## Testing

- Create spec at `spec/forms/thing_form_spec.rb`
- Test `save` returns `true` with valid params
- Test `save` returns `false` / adds errors with invalid params
- Test side effects in `persist!` (record creation, attachments, service calls)
