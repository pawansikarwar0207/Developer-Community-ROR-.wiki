Welcome to the Login using OTP

I added User Authentication using OTP (One-Time Password) for user login, making the application more secure. Here's a quick overview of the steps I took:

**Migration**: Created a migration to add an `otp` field to the User model.

```
rails g migration add_otp_field_to_user otp:string
```
**it generate the migration -**

```
  def change
    add_column :users, :otp, :string
  end
```
**then run rails db:migrate**

so the otp field is inserted into the user table in schema - 
like this - 
```
t.string "otp"
```
**then run**
```
rails generate mailer UserMailer
```

it will add into the **app/mailers/user_mailer**

in **user_mailer**
```
class UserMailer < ApplicationMailer
  def send_otp_email(user, otp, otp_verification_url)
    @user = user
    @otp = otp
    @otp_verification_url = otp_verification_url
    mail(to: @user.email, subject: 'OTP Verification')
  end
end

```

it will also generate the view template in

**app/view in the name of user_mailer**

in **app/views/user_mailer**, add the file  **send_otp_email.html.erb**

into the **send_otp_email.html.erb**

```
<h1>Your OTP Verification Code:</h1>
<p><%= @otp %></p>
```

then in **app/controllers/users/session_controller.rb**

customize this session_controller like  this

```
class Users::SessionsController < Devise::SessionsController
  before_action :configure_sign_in_params, only: [:create]

  def session_id
    @user = User.find(params[:id])
  end

  def generate_otp
    email = params[:email]
    @user = User.find_by(email: email)

    if @user
      @user.generate_otp # Generate and save the OTP
      @user.generate_otp_token # Generate and save the OTP token
      @user.save

      otp_verification_url = session_id_url(id: @user.id)
      UserMailer.send_otp_email(@user, @user.otp, otp_verification_url).deliver_now

      flash.now[:notice] = "OTP sent to your email." # Update the flash message here
    else
      flash.now[:alert] = 'User not found, You must complete your profile before logging in'
    end
    respond_to do |format|
      format.js
      format.html
    end
  end

  def verify_otp
    user = User.find_by(id: params[:id])

    if user && user.valid_otp?(params[:otp])
      sign_in(user) # Assuming you're using Devise or another authentication gem
      flash[:notice] = "Signed in successfully."
      redirect_to root_path # You can redirect to the desired path after successful sign-in
    else
      flash[:alert] = "Invalid OTP. Please try again."
      @user = user
      redirect_to new_user_session_path
    end
  end

 def configure_sign_in_params
    devise_parameter_sanitizer.permit(:sign_in, keys: [:email, :otp])
  end
end
```

in **user.rb**
```
 attr_accessor :otp_token

 def generate_otp
    self.otp = SecureRandom.random_number(100000..999999).to_s.rjust(6, '0')
    generate_otp_token # Generate and save the OTP token
    save
  end

  def generate_otp_token
    self.otp_token = SecureRandom.hex(16)
  end

  def valid_otp?(otp)
    self.otp == otp
  end 
```

then in **app/views/users/sessions/new.html.erb** add this - 

```
  <div class="flash-otp alert alert-danger d-none">
  </div>
  
<div class="text-center text-lg-start mt-2 pt-2">
          <!-- Tabs for different authentication options -->
          <ul class="nav nav-pills mb-3" id="pills-tab" role="tablist">
            <li class="nav-item" role="presentation">
              <button class="nav-link active" id="pills-email-password-tab" data-bs-toggle="pill" data-bs-target="#pills-email-password" type="button" role="tab" aria-controls="pills-email-password" aria-selected="true">Email/Password</button>
            </li>
            <li class="nav-item" role="presentation">
              <button class="nav-link" id="pills-otp-tab" data-bs-toggle="pill" data-bs-target="#pills-otp" type="button" role="tab" aria-controls="pills-otp" aria-selected="false">OTP</button>
            </li>
            <li class="nav-item" role="presentation">
              <button class="nav-link" id="pills-google-tab" data-bs-toggle="pill" data-bs-target="#pills-google" type="button" role="tab" aria-controls="pills-google" aria-selected="false">Google</button>
            </li>
          </ul>
          <div class="tab-content" id="pills-tabContent">
            <div class="tab-pane fade show active" id="pills-email-password" role="tabpanel" aria-labelledby="pills-email-password-tab">
              <%= render 'email_password_form' %>
            </div>
            <div class="tab-pane fade" id="pills-otp" role="tabpanel" aria-labelledby="pills-otp-tab">
              <%= label_tag :email %>
              <%= email_field_tag :email, nil, class: "form-control mt-2 mb-2", placeholder: "Enter your email address" %>

              <%= link_to 'Send OTP', "javascript:void(0);", onclick: "sendOtp(this)", class:'btn btn-primary mt-2' %>
            </div>
            <div class="tab-pane fade" id="pills-google" role="tabpanel" aria-labelledby="pills-google-tab">
              <%= button_to 'Sign with Google', user_google_oauth2_omniauth_authorize_path, method: :post, data: { turbo: 'false' }, class: 'btn btn-outline-danger' %>
            </div>
          </div>
        </div>
```

then add a file **_email_password_form.html.erb** into the **app/views/users/sessions** & into the **_email_password_form.html.erb**, add the form - 

```
<div class="mt-3">
  <%= form_for(@user, as: :user, url: session_path(:user)) do |f| %>
    <div class="form-outline mb-2">
      <%= f.label :email, class: "form-label" %>
      <%= f.email_field :email, autofocus: true, autocomplete: "email", name:"user[email]", class: "form-control", placeholder: "Enter a valid email address" %>
    </div>
    <!-- Password input -->
    <div class="form-outline mb-2">
      <%= f.label :password, class:"form-label" %><br />
      <%= f.password_field :password, autocomplete: "current-password", class:"form-control",
      placeholder:"Enter password" %>
    </div>
    <div class="text-center text-lg-start mt-2 pt-2">
      <%= f.submit "Log In", class: "btn btn-primary", style: "padding-left: 2.5rem; padding-right: 2.5rem;" %>
      <%= link_to 'Sign Up', new_user_registration_path, class: "btn btn-primary", style: "padding-left: 2.5rem; padding-right: 2.5rem;" %>
    </div>
    <div class="d-flex justify-content-between align-items-center mt-1">
      <%= link_to "Forgot your password?", new_password_path(resource_name) %>
    </div>
  <% end %>
</div>

```

then add a file **_session_id.html.erb** into the **app/views/users/sessions** & into the **_session_id.html.erb**, add the form - 

```
<%= form_with(url: verify_otp_path(id: @user.id), method: :post) do |f| %>
  <div class="form-outline mb-2">
    <%= f.label :otp, class: "form-label" %>
    <%= f.text_field :otp, class: "form-control", placeholder: "Enter OTP" %>
  </div>
  <div class="text-center text-lg-start mt-2 pt-2">
    <%= f.submit "Verify OTP", class: "btn btn-primary", style: "padding-left: 2.5rem; padding-right: 2.5rem;" %>
  </div>
<% end %>
```

then add a file **generate_otp.js.erb** into the **app/views/users/sessions** & into the **generate_otp.js.erb**, add this - 

```
<% if flash[:alert].present? %>
  $('.flash-otp').removeClass('d-none');
  $('.flash-otp').html("<%= flash[:alert] %>")
<% else %>
  $("#pills-otp").html('<%= escape_javascript render('session_id') %>');
<% end %>
```


in **config/routes.rb**

```
  devise_scope :user do
    get '/generate_otp', to: 'users/sessions#generate_otp', as: :generate_otp
    get '/session_id/:id', to: 'users/sessions#session_id', as: :session_id
    post '/verify_otp', to: 'users/sessions#verify_otp', as: :verify_otp
  end
```

and the last one don't forget to **restart your server**



