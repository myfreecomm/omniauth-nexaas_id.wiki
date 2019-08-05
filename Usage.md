### Provider NexaasID

`OmniAuth::Strategies::NexaasID` is simply a Rack middleware. Read the [OmniAuth docs](https://github.com/omniauth/omniauth) for detailed information.

Here’s a quick example, adding the middleware to a Rails app in `config/initializers/omniauth.rb`:

```ruby
Rails.application.config.middleware.use OmniAuth::Builder do
  provider :nexaas_id, ENV['NEXAAS_ID_TOKEN'], ENV['NEXAAS_ID_SECRET']
end
```

You can optionally specify the URL as an option (useful in case you want to point to Nexaas ID’s staging environment):

```ruby
Rails.application.config.middleware.use OmniAuth::Builder do
  provider :nexaas_id, ENV['NEXAAS_ID_TOKEN'], ENV['NEXAAS_ID_SECRET'], client_options: { site: ENV['NEXAAS_ID_URL'] }
end
```

If you want user’s all e-mails, you need to pass another parameter to the configuration:

```ruby
Rails.application.config.middleware.use OmniAuth::Builder do
  provider :nexaas_id, ENV['NEXAAS_ID_TOKEN'], ENV['NEXAAS_ID_SECRET'], client_options: { site: ENV['NEXAAS_ID_URL'] }, list_emails: true
end
```

### Provider NexaasIDPasswordless

`OmniAuth::Strategies::NexaasIDPasswordless` is simply a Rack middleware. Read the [OmniAuth docs](https://github.com/omniauth/omniauth) for detailed information.

This provider introduces a new authorization endpoint, which must be passed as a parameter on initialization. In addition, you must inform which token will be used to identify the user in nexaasID through the passwordless_token parameter.

Here’s a quick example, adding the middleware to a Rails app in `config/initializers/omniauth.rb`.

```ruby
Rails.application.config.middleware.use OmniAuth::Builder do
  provider :nexaas_id_passwordless, ENV['NEXAAS_ID_TOKEN'], ENV['NEXAAS_ID_SECRET'], client_options: { authorize_url: 'oauth/passwordless/authorize' }, authorize_params: { passwordless_token: 'token-123' }
end
```

You can optionally specify the URL as an option (useful in case you want to point to Nexaas ID’s staging environment):

```ruby
Rails.application.config.middleware.use OmniAuth::Builder do
  provider :nexaas_id_passwordless, ENV['NEXAAS_ID_TOKEN'], ENV['NEXAAS_ID_SECRET'], client_options: { authorize_url: 'oauth/passwordless/authorize', site: ENV['NEXAAS_ID_URL'] }, authorize_params: { passwordless_token: 'token-123' }
end
```

If you want user’s all e-mails, you need to pass another parameter to the configuration:

```ruby
Rails.application.config.middleware.use OmniAuth::Builder do
  provider :nexaas_id_passwordless, ENV['NEXAAS_ID_TOKEN'], ENV['NEXAAS_ID_SECRET'], client_options: { authorize_url: 'oauth/passwordless/authorize', site: ENV['NEXAAS_ID_URL'] }, authorize_params: { passwordless_token: 'token-123' }, list_emails: true
end
```