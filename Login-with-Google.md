First add the following **gem** into the application - 

```
gem 'omniauth'
gem 'omniauth-google-oauth2'
gem 'omniauth-rails_csrf_protection', '~> 1.0'
```

the run **bundle install** on terminal

it will generate the file **omniauth_callbacks_controller.rb** into the **app/controllers/user** & into the **omniauth_callbacks_controller.rb**

```
class Users::OmniauthCallbacksController < Devise::OmniauthCallbacksController

 def google_oauth2
   handle_auth "Google"
 end

 def github
   handle_auth "Github"
 end


 def handle_auth(kind)
    # You need to implement the method below in your model (e.g. app/models/user.rb)
    @user = User.from_omniauth(request.env['omniauth.auth'])

    if @user.persisted?
      flash[:notice] = I18n.t 'devise.omniauth_callbacks.success', kind: kind
      sign_in_and_redirect @user, event: :authentication
    else
      session['devise.auth_data'] = request.env['omniauth.auth'].except('extra') # Removing extra as it can overflow some session stores
      redirect_to new_user_registration_url, alert: @user.errors.full_messages.join("\n")
    end
  end

end
```
then in **app/controllers/users/sessions_controller.rb**

```
 def after_sign_out_path_for(_resource_or_scope)
    new_user_session_path
  end

  def after_sign_in_path_for(resource_or_scope)
    stored_location_for(resource_or_scope) || root_path
  end
```
then in **app/models/user.rb** 

```
devise ::omniauthable, omniauth_providers: [:google_oauth2]
```
```
def self.from_omniauth(access_token)
    data = access_token.info
    user = User.where(email: data['email']).first
    unless user
      user = User.create(
        email: data['email'],
        password: Devise.friendly_token[0,20],
        first_name: data['first_name'],
        last_name: data['last_name'],
        username: data['name'],
       )
    end
    user
  end
```

in add the button for **google login** where you want to place it- 

```
<%= button_to 'Sign with Google', user_google_oauth2_omniauth_authorize_path, method: :post, data: { turbo: 'false' }, class: 'btn btn-outline-danger' %>

```

in **routes.rb** - 

```
devise_for :users, controllers: {
 omniauth_callbacks: 'users/omniauth_callbacks'
}
```

and the last one don't forget to **restart your server**


