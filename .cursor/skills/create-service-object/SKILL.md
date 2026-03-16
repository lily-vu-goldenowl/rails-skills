---
name: create-service-object
description: Create a Service Object following Rails conventions. Use when asked to add business logic, create a service, or extract logic from a controller/model.
---

# Create Service Object

## When to Use

- Business logic that doesn't belong in a model or controller
- Multi-step operations (e.g., create record + send notification + track event)
- Orchestrating calls to external APIs
- Any operation invoked from multiple places

## File Location

- Simple/root-level: `app/services/my_service.rb`
- Domain-namespaced: `app/services/domain_services/my_service.rb`

Use namespacing when the domain has multiple related services (e.g., `UserServices::`, `DomainServices::`, `ApplicationServices::`).

## Structure

Every service MUST:

1. `include Service` (from `lib/helpers.rb`) — provides `.call` class method
2. Define `initialize` — accepts params, performs early validation
3. Define `call` — contains the main logic, returns a meaningful result

## Template: Simple Service

```ruby
# frozen_string_literal: true

class DoSomethingService
  include Service

  def initialize(user, params = {})
    @user = user
    @params = params
  end

  def call
    # main logic here
  end

  private

  # helper methods
end
```

## Template: Namespaced Service with Transactions and Custom Exceptions

```ruby
# frozen_string_literal: true

module DomainServices
  class CreateSomethingService
    include Service

    def initialize(record, params)
      @record = record
      @params = params
      validate
    end

    def call
      ActiveRecord::Base.transaction do
        @record.update!(@params)
        OtherService.call(@record)
      end

      @record
    end

    private

    def validate
      raise RecordInvalid unless @record.present?
    end

    RecordInvalid = Class.new(StandardError)
  end
end
```

## Conventions

- Name ends with `Service` suffix
- Call via class method: `MyService.call(args)`
- Validate inputs in `initialize`; raise custom exceptions on failure
- Define custom exceptions as `Name = Class.new(StandardError)` inside the class
- Use `ActiveRecord::Base.transaction` for multi-step writes
- Compose services by calling other services: `OtherService.call(...)`
- Track analytics events when relevant (e.g., via your app's analytics service)
- Enqueue background work via Sidekiq jobs, not inline

## Testing

- Create spec at `spec/services/` mirroring the service path
- Test the `.call` class method
- Test validations raise expected exceptions
- Mock external service calls
