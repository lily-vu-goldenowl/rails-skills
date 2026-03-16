---
name: create-api-endpoint
description: Create an API v1 endpoint following Rails conventions. Use when asked to add a new API endpoint, controller, serializer, or policy.
---

# Create API v1 Endpoint

## When to Use

- Adding a new REST API endpoint under `api/v1`
- Creating supporting serializer, policy, or routes for an endpoint

## Steps

1. Add routes in `config/routes.rb`
2. Create controller in `app/controllers/api/v1/`
3. Create serializer in `app/serializers/`
4. Create policy in `app/policies/` (**always required**)
5. Create request spec in `spec/requests/api/v1/`

## 1. Routes

Add inside the existing `namespace :api` → `namespace :v1` block in `config/routes.rb`.

**Public resource:**

```ruby
namespace :v1 do
  resources :things, only: %i[index show]
end
```

**User-scoped resource** (most common):

```ruby
namespace :v1 do
  resource :user, only: [] do
    scope module: 'user' do
      resources :things, only: %i[index show create update destroy]
    end
  end
end
```

## 2. Controller

Inherit from `Api::ApiController`. Place user-scoped controllers in `app/controllers/api/v1/user/`.

```ruby
# frozen_string_literal: true

module Api
  module V1
    module User
      class ThingsController < Api::ApiController
        before_action :authenticate_request!

        def index
          things = policy_scope(::Thing, policy_scope_class: User::ThingPolicy::Scope)
          render json: things, each_serializer: ThingSerializer
        end

        def show
          thing = current_user.things.find(params[:id])
          authorize thing, policy_class: User::ThingPolicy
          render json: thing, serializer: ThingSerializer, include: %w[association_name]
        end

        def create
          authorize ::Thing.new, policy_class: User::ThingPolicy
          form = ThingForm.new(nil, current_user, thing_params)
          if form.save
            render json: form.thing, serializer: ThingSerializer, status: :created
          else
            render json: { errors: form.errors }, status: :unprocessable_entity
          end
        end

        def update
          thing = current_user.things.find(params[:id])
          authorize thing, policy_class: User::ThingPolicy
          form = ThingForm.new(thing, current_user, thing_params)
          if form.save
            render json: thing.reload, serializer: ThingSerializer
          else
            render json: { errors: form.errors }, status: :unprocessable_entity
          end
        end

        def destroy
          thing = current_user.things.find(params[:id])
          authorize thing, policy_class: User::ThingPolicy
          thing.destroy
          render json: {}, status: :ok
        end

        private

        def thing_params
          params.require(:thing).permit(:name, :amount)
        end
      end
    end
  end
end
```

### Key Patterns

- `before_action :authenticate_request!` — JWT auth, sets `@current_user`
- `authorize record, policy_class: XPolicy` — Pundit authorization on specific records
- `policy_scope(::Model)` — Pundit scope for index (filters by user context)
- Use Form Objects for create/update; Service Objects for complex operations
- `current_user` returns a `NilObject` if unauthenticated (safe to call methods on)
- `pundit_user` returns `UserContext.new(current_user, params[:user_type])` — policies receive this

### Success Response Format

Always wrap successful responses in a `data` key:

| Action | Render pattern |
|---|---|
| `index` (collection) | `render json: things, each_serializer: ThingSerializer` |
| `show` / `update` / `create` (single) | `render json: thing, serializer: ThingSerializer, include: %w [association_name]` |
| `destroy` | `render json: { data: {}, status: :ok }` |

## 3. Serializer

```ruby
# frozen_string_literal: true

class ThingSerializer < ActiveModel::Serializer
  attributes :id, :name, :amount, :created_at, :updated_at

  has_one :user
  has_many :documents
end
```

### Conventions

- One serializer per model (reuse across controllers)
- Only expose attributes the API consumer needs
- Use `has_one` / `has_many` for associations (controlled via `include` param in controller)
- For different contexts, create separate serializers (e.g., `ThingSerializer`, `ThingDetailSerializer`)

## 4. Policy (**Required for every endpoint**)

A Pundit policy **must always** be created or updated when adding a new API endpoint. Never rely solely on scoping via `current_user` associations — authorization intent must be explicit in a policy.

### Naming Convention — Mirror the Controller Namespace

The policy file path and class name must mirror the controller's namespace, **stripping only the `Api::V1::` prefix**.

| Controller | Policy class | Policy file |
|---|---|---|
| `Api::V1::User::ThingsController` | `User::ThingPolicy` | `app/policies/user/thing_policy.rb` |
| `Api::V1::Admin::ReportsController` | `Admin::ReportPolicy` | `app/policies/admin/report_policy.rb` |
| `Api::V1::Documents::AttachmentsController` | `Documents::AttachmentPolicy` | `app/policies/documents/attachment_policy.rb` |
| `Api::V1::ThingsController` (top-level) | `ThingPolicy` | `app/policies/thing_policy.rb` |

**Rule:** take the controller's full module path, drop `Api::V1::`, singularize the final class name, and append `Policy`.

When calling `authorize` or `policy_scope` in the controller, always pass `policy_class:` explicitly so Pundit resolves to the namespaced policy:

```ruby
authorize thing, policy_class: User::ThingPolicy
policy_scope(::Thing, policy_scope_class: User::ThingPolicy::Scope)
```

### Template

Policies receive `UserContext` (wrapping `user` and `user_type`) as the first argument.

```ruby
# frozen_string_literal: true

module User
  class ThingPolicy
    attr_reader :user_context, :user, :user_type, :record

    def initialize(user_context, record)
      @user_context = user_context
      @user = user_context.user
      @user_type = user_context.user_type
      @record = record
    end

    def index?
      true
    end

    def show?
      owner?
    end

    def create?
      true
    end

    def update?
      owner?
    end

    def destroy?
      owner?
    end

    private

    def owner?
      @record.user_id == @user.id
    end

    class Scope
      attr_reader :user_context, :user, :user_type, :scope

      def initialize(user_context, scope)
        @user_context = user_context
        @user = user_context.user
        @user_type = user_context.user_type
        @scope = scope
      end

      def resolve
        scope.where(user: @user)
      end
    end
  end
end
```

### Key Points

- **Every controller action must call `authorize` or `policy_scope`** — no exceptions
- `index` → `policy_scope(::Model, policy_scope_class: Ns::ThingPolicy::Scope)`
- `show`, `update`, `destroy` → `authorize record, policy_class: Ns::ThingPolicy`
- `create` → `authorize ::Thing.new, policy_class: Ns::ThingPolicy` before building the form
- Always pass `policy_class:` / `policy_scope_class:` explicitly — never rely on Pundit's automatic class inference
- `UserContext` is defined in `app/policies/user_context.rb`
- `user_type` distinguishes user roles/context (e.g., owner, viewer)
- `Scope#resolve` filters records for `policy_scope` in controllers
- If a policy already exists for the model in the correct namespace, extend it with the new action method rather than creating a duplicate

## 5. Request Spec

```ruby
# frozen_string_literal: true

require 'rails_helper'

RSpec.describe 'Api::V1::User::Things', type: :request do
  let(:user) { create(:user) }
  let(:headers) { auth_headers_for(user) }

  describe 'GET /api/v1/user/things' do
    it 'returns things for the current user' do
      create_list(:thing, 3, user: user)
      get '/api/v1/user/things', headers: headers
      expect(response).to have_http_status(:ok)
      expect(json_response.size).to eq(3)
    end
  end
end
```

## Error Handling

`ApiController` provides standardized error responses:

- `render_unauthorized` — 401
- `render_forbidden(exception)` — 403 with JSON API error
- `render_error(exception)` — 422 with JSON API error
- `render_no_content` — 404

Rescue specific exceptions in controllers when needed:

```ruby
rescue_from ActiveRecord::RecordNotFound, with: :render_no_content
```
