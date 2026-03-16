---
name: write-rspec-tests
description: Write RSpec tests following Rails conventions. Use when asked to write specs, tests, or add test coverage for models, controllers, services, forms, policies, jobs, or request specs.
---

# Write RSpec Tests

## When to Use

- Writing new specs for models, services, forms, policies, request endpoints, controllers, or jobs
- Adding test coverage to existing code
- Generating spec files for newly created classes

## General Conventions

- Always start with `# frozen_string_literal: true` and `require 'rails_helper'`
- Use `FactoryBot.create` / `create` for record setup (FactoryBot syntax methods are included globally)
- Use `let` / `let!` for lazy/eager test data; use `subject` for the thing under test
- Use `described_class` to reference the class being tested
- Use `describe` for methods/features, `context` for conditional branches (`when ...`)
- Use `before` / `after` blocks for setup/teardown (e.g., `Timecop.freeze` / `Timecop.return`)
- Use Shoulda Matchers for association and validation one-liners
- Use `expect { ... }.to change(...)` for side-effect assertions
- Mock external services: `expect(SomeService).to receive(:call).with(...)`
- Callbacks are globally skipped (`ActiveRecord::Base.skip_callbacks = true`); tag with `callbacks: true` to re-enable
- DatabaseCleaner runs per-example (transaction strategy by default)
- VCR cassettes: tag with `vcr: { cassette_name: '...' }` for external HTTP calls

## Available Helpers

Included via `rails_helper.rb` — available in all specs:

| Helper | Usage |
|---|---|
| `valid_headers(user)` | Returns `{ 'Authorization' => 'Bearer ...', 'Content-Type' => 'application/json' }` |
| `invalid_headers` | Returns headers with nil Authorization |
| `api_sign_in(user)` | Sets auth header on `request` object (controller specs only) |
| `do_request(...)` | Auto-extracts HTTP method + action from describe string (controller specs only) |
| `serialize(resource, **opts)` | Serializes via ActiveModelSerializers for comparison |
| `wrap_data(params)` | Wraps params in `{ data: { attributes: params } }` |
| `expected_body_json` | Returns `expect(JSON.parse(response.body))` |

## File Locations

| Spec type | Path pattern |
|---|---|
| Model | `spec/models/<model>_spec.rb` |
| Form | `spec/forms/<form>_spec.rb` |
| Service | `spec/services/<namespace>/<service>_spec.rb` |
| Policy | `spec/policies/<policy>_spec.rb` |
| Request | `spec/requests/api/v1/<resource>_spec.rb` |
| Controller (legacy) | `spec/controllers/api/V1/User/<controller>_spec.rb` |
| Job | `spec/jobs/<job>_spec.rb` |

## 1. Model Spec

Use `type: :model`. Test associations, validations, enums, scopes, and instance methods.

```ruby
# frozen_string_literal: true

require 'rails_helper'

RSpec.describe Thing, type: :model do
  describe 'associations' do
    subject { create(:thing) }

    it { should belong_to(:user) }
    it { should belong_to(:category).optional }
    it { should have_many(:documents).dependent(:destroy) }
    it { should have_one(:profile) }
  end

  describe 'validations' do
    it { is_expected.to validate_presence_of(:name) }
    it { is_expected.to validate_presence_of(:status) }
  end

  describe 'enums' do
    it { should define_enum_for(:status).with_values(draft: 0, active: 1, removed: 2) }

    it 'defaults to draft status' do
      expect(Thing.new.status).to eq('draft')
    end
  end

  describe '#some_method' do
    let(:user) { create(:user) }
    let(:thing) { create(:thing, user: user) }

    context 'when condition is met' do
      it 'returns expected result' do
        expect(thing.some_method).to eq expected_value
      end
    end

    context 'when condition is not met' do
      it 'returns nil' do
        expect(thing.some_method).to be_nil
      end
    end
  end

  describe '.class_method' do
    let!(:active_things) { create_list(:thing, 3, status: :active) }
    let!(:draft_thing) { create(:thing, status: :draft) }

    it 'returns only active records' do
      expect(described_class.class_method).to include(*active_things)
      expect(described_class.class_method).not_to include(draft_thing)
    end
  end
end
```

### Key Patterns

- Use `should` syntax (Shoulda Matchers) for associations: `it { should belong_to(:user) }`
- Use `is_expected.to` for validations: `it { is_expected.to validate_presence_of(:name) }`
- Use `let!` for records that must exist before the test runs (e.g., for scope/query tests)
- Use `create_list` for bulk records
- Test tree/parent-child relationships with `expect { parent.destroy }.to change(Model, :count).by(-N)`
- Use `shared_examples` for repeated type-checking patterns

## 2. Form Spec

Test `save` return value, validation errors, and side effects from `persist!`.

```ruby
# frozen_string_literal: true

require 'rails_helper'

describe ThingForm do
  let(:user) { FactoryBot.create :user }
  let(:category) { FactoryBot.create :category }
  let(:name) { 'Test Thing' }
  let(:params) do
    {
      name:,
      category_id: category.id
    }
  end

  subject { described_class.new(nil, user, params) }

  describe '.validate' do
    context 'when required fields are missing' do
      let(:name) { nil }
      it 'returns validation errors' do
        subject.valid?
        expect(subject.errors[:name].size).to eq 1
      end
    end
  end

  describe '.persist!' do
    it 'creates a new record' do
      expect { subject.save }.to change(Thing, :count).by(1)
    end

    it 'assigns correct attributes' do
      subject.save
      thing = Thing.last
      expect(thing.name).to eq name
      expect(thing.user).to eq user
    end

    context 'when updating an existing record' do
      let(:existing_thing) { FactoryBot.create :thing, user: user }
      subject { described_class.new(existing_thing, user, params) }

      it 'does not create a new record' do
        expect { subject.save }.to change(Thing, :count).by(0)
      end

      it 'updates attributes' do
        subject.save
        expect(existing_thing.reload.name).to eq name
      end
    end

    context 'when form triggers external services' do
      it 'calls the expected service' do
        expect(SomeService).to receive(:call).with(user, Hash)
        subject.save
      end
    end

    context 'when form enqueues a job' do
      it 'enqueues the expected job' do
        ActiveJob::Base.queue_adapter = :test
        expect { subject.save }.to have_enqueued_job(SomeJob).with(anything)
      end
    end
  end
end
```

### Key Patterns

- Use `describe` to mirror the method name: `.validate` and `.persist!`
- Use `let` variables for individual params to override in `context` blocks
- Test `subject.valid?` + `subject.errors[:field]` for validation specs
- Test `expect { subject.save }.to change(Model, :count).by(N)` for persistence
- Test service calls with `expect(Service).to receive(:call).with(...)`

## 3. Service Spec

Test the `.call` class method, input validations (custom exceptions), and side effects.

```ruby
# frozen_string_literal: true

require 'rails_helper'

describe DomainServices::DoSomethingService do
  let(:user) { FactoryBot.create :user }
  let(:record) { FactoryBot.create :thing, user: user }

  subject { described_class.call(record) }

  describe 'validations' do
    context 'when record is invalid' do
      let(:record) { nil }
      it { expect { subject }.to raise_error described_class::RecordInvalid }
    end

    context 'when precondition is not met' do
      let(:record) { FactoryBot.create :thing, status: :draft }
      it { expect { subject }.to raise_error described_class::InvalidState }
    end
  end

  describe 'call' do
    it 'performs the expected state change' do
      expect(record.active?).to eq false
      subject
      expect(record.reload.active?).to eq true
    end

    it 'returns the updated record' do
      expect(subject).to be_kind_of Thing
    end

    it 'calls dependent service' do
      expect(OtherService).to receive(:call).with(record)
      subject
    end

    it 'creates related records' do
      expect { subject }.to change(AuditLog, :count).by(1)
    end

    it 'tracks analytics event' do
      expect(AnalyticsService).to receive(:track).with(user, :thing_activated, Hash)
      subject
    end
  end
end
```

### Key Patterns

- Define `subject` as `described_class.call(args)` — test the class method, not `new.call`
- Exception specs: `expect { subject }.to raise_error described_class::CustomError`
- For services that use `new(...).call` pattern: `subject { described_class.new(args).call }`
- Mock external calls: `allow(subject).to receive_message_chain(:external_client, :method) { value }`
- Use `before :each` with `allow`/`receive` for stubs that apply to all examples

## 4. Request Spec (Preferred for API testing)

Test HTTP endpoints end-to-end. Use `type: :request`.

```ruby
# frozen_string_literal: true

require 'rails_helper'

describe 'Api::V1::User::Things', type: :request do
  let(:user) { FactoryBot.create :user }
  let(:token) { "Bearer #{user.JWT_token}" }

  describe '.index' do
    let!(:things) { FactoryBot.create_list(:thing, 3, user: user) }

    it 'returns a list of records' do
      get api_v1_user_things_url, headers: { 'Authorization' => token }
      assert_response :success
      expect(JSON.parse(response.body)['data'].count).to eq 3
    end

    context 'when unauthenticated' do
      it 'returns unauthorized' do
        get api_v1_user_things_url
        assert_response 401
      end
    end
  end

  describe '.show' do
    let(:thing) { FactoryBot.create :thing, user: user }

    it 'returns the record' do
      get api_v1_user_thing_url(thing.id), headers: { 'Authorization' => token }
      assert_response :success
      expect(JSON.parse(response.body)['data']['id']).to eq thing.id
    end
  end

  describe '.create' do
    let(:params) do
      { data: { attributes: { name: 'New Thing', amount: 100 } } }
    end

    it 'creates and returns the record' do
      post api_v1_user_things_url, params: params, headers: { 'Authorization' => token }
      assert_response :success
      expect(JSON.parse(response.body)['data']['attributes']['name']).to eq 'New Thing'
    end

    context 'when params are invalid' do
      let(:params) { { data: { attributes: { name: nil } } } }

      it 'returns unprocessable entity' do
        post api_v1_user_things_url, params: params, headers: { 'Authorization' => token }
        assert_response 422
      end
    end
  end

  describe '.update' do
    let(:thing) { FactoryBot.create :thing, user: user }
    let(:params) { { data: { attributes: { name: 'Updated' } } } }

    it 'updates the record' do
      put api_v1_user_thing_url(thing.id), params: params, headers: { 'Authorization' => token }
      assert_response :success
      expect(thing.reload.name).to eq 'Updated'
    end
  end

  describe '.destroy' do
    let!(:thing) { FactoryBot.create :thing, user: user }

    it 'deletes the record' do
      expect {
        delete api_v1_user_thing_url(thing.id), headers: { 'Authorization' => token }
      }.to change(Thing, :count).by(-1)
      assert_response :success
    end
  end
end
```

### Key Patterns

- Auth: `let(:token) { "Bearer #{user.JWT_token}" }` passed via `headers: { 'Authorization' => token }`
- Use Rails URL helpers: `api_v1_user_things_url`, `api_v1_user_thing_url(id)`
- Use `assert_response` for status checks (`:success`, 401, 403, 422)
- Parse response: `JSON.parse(response.body)['data']`
- Response wraps in `data` key (ActiveModelSerializers convention)
- Use `params:` with Ruby 3 shorthand syntax
- VCR for external APIs: `describe '.create', vcr: { cassette_name: 'cassette_name' }`
- Describe blocks use method names: `.index`, `.show`, `.create`

## 5. Policy Spec

Test `Scope#resolve` and action methods. Policies receive `UserContext`.

```ruby
# frozen_string_literal: true

require 'rails_helper'

describe User::ThingPolicy do
  let(:user) { FactoryBot.create :user }
  let(:user_mode) { 'owner' }
  let(:user_context) { UserContext.new(user, user_mode) }

  describe '.scope' do
    subject { described_class::Scope.new(user_context, Thing) }

    let!(:owned_thing) { FactoryBot.create :thing, user: user }
    let!(:other_thing) { FactoryBot.create :thing }

    context 'when user is owner' do
      it 'returns records belonging to user' do
        expect(subject.resolve).to include owned_thing
      end

      it 'excludes records not belonging to user' do
        expect(subject.resolve).not_to include other_thing
      end
    end

    context 'when user has limited role' do
      let(:user_mode) { 'viewer' }

      it 'returns scoped records per policy' do
        expect(subject.resolve).not_to include owned_thing
      end
    end
  end

  describe 'permissions' do
    subject { described_class.new(user_context, thing) }
    let(:thing) { FactoryBot.create :thing, user: user }

    it { expect(subject.show?).to be true }
    it { expect(subject.update?).to be true }

    context 'when user does not own the record' do
      let(:thing) { FactoryBot.create :thing }

      it { expect(subject.show?).to be false }
      it { expect(subject.update?).to be false }
    end
  end
end
```

### Key Patterns

- Create `UserContext.new(user, user_mode)` — mirrors how policies work in controllers
- Test `Scope#resolve` with `include` / `not_to include`
- Test action methods directly: `subject.show?`, `subject.update?`
- Vary `user_mode` via `let` to test different user roles (owner vs viewer)

## 6. Controller Spec (Legacy — prefer request specs)

Only use for existing controller specs. Use `type: :controller` with `api_sign_in`.

```ruby
# frozen_string_literal: true

require 'rails_helper'

RSpec.describe Api::V1::User::ThingsController, type: :controller do
  let(:user) { FactoryBot.create :user }

  before { api_sign_in(user) }

  describe 'GET #index' do
    before { do_request }

    it 'returns success' do
      expect(response).to have_http_status(:success)
    end

    it 'returns expected data' do
      expected_body_json.to eq(
        JSON.parse(
          serialize(Thing.all, each_serializer: ThingSerializer).to_json
        )
      )
    end
  end
end
```

### Key Patterns

- Auth via `api_sign_in(user)` in `before` block
- Use `do_request(params)` — auto-infers HTTP method and action from describe string
- Compare response body via `expected_body_json.to eq(JSON.parse(serialize(...).to_json))`
- These use Warden mock, not JWT headers

## 7. Job Spec

```ruby
# frozen_string_literal: true

require 'rails_helper'

RSpec.describe SomeJob, type: :job do
  include ActiveJob::TestHelper

  let(:user) { FactoryBot.create :user }
  subject(:job) { described_class.perform_later(user.id) }

  it 'queues the job' do
    expect { job }
      .to change(ActiveJob::Base.queue_adapter.enqueued_jobs, :size).by(1)
  end

  it 'performs the expected work' do
    perform_enqueued_jobs { job }
    expect(user.reload.some_attribute).to eq expected_value
  end
end
```

## Running Specs

```bash
# Single file
bundle exec rspec spec/models/thing_spec.rb

# Single example by line
bundle exec rspec spec/models/thing_spec.rb:15

# By tag
bundle exec rspec --tag focus
```
