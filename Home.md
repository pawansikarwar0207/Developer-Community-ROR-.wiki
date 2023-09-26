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
  def send_otp_email(user, otp_verification_url)
    @user = user
    @otp = user.otp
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
<%= link_to "Verify OTP", @otp_verification_url %>
```

then in **app/controllers/users/session_controller.rb**

customize this session_controller like  this

```
class Users::SessionsController < Devise::SessionsController
  before_action :configure_sign_in_params, only: [:create]

  def new
    @user = User.new
  end

  def create
    self.resource = User.find_by(email: params[:user][:email])

    if resource
      # Generate and save the OTP
      resource.generate_otp
      resource.generate_otp_token # Generate a unique OTP token
      resource.save

      # Send the OTP email with verification link
      otp_verification_url = otp_verification_url(token: resource.otp_token)
      UserMailer.send_otp_email(resource, otp_verification_url).deliver_now

      set_flash_message!(:notice, :signed_in)
      session[:email] = resource.email
      redirect_to otp_verification_path, notice: "OTP sent to your email."
    else
      # Handle the case where the email address was not found
      flash.now[:alert] = "Email address not found."
      redirect_to new_user_registration_path, alert: "You must complete your profile before logging in."
    end
  end

  def otp_verification
    @user = User.find_by(email: session[:email])
  end

  def verify_otp
    email = params[:user][:email]
    @user = User.find_by(email: params[:user][:email])

    if @user && @user.valid_otp?(params[:user][:otp]) && @user.valid_password?(params[:user][:password])
      sign_in(resource_name, @user)
      set_flash_message!(:notice, :signed_in)
      
      @otp_verified = true

      redirect_to root_path, notice: "Logged in successfully"
    else
      @otp_verified = false
      flash[:alert] = "Invalid OTP. Please enter a valid OTP."
      render :otp_verification, locals: { email: email, user: @user }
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

then in **app/views/users/sessions/new.html.erb** add this form - 

```
    <%= form_for(resource, as: resource_name, url: session_path(resource_name)) do |f| %>
        <div class="form-outline mb-2">
          <%= f.label :email, class: "form-label" %>
          <%= f.email_field :email, autofocus: true, autocomplete: "email", name:"user[email]", class: "form-control", placeholder: "Enter a valid email address" %>
        </div>
        <div class="text-center text-lg-start mt-2 pt-2">
          <%= f.submit "Send OTP", class: "btn btn-primary", style: "padding-left: 2.5rem; padding-right: 2.5rem;" %>
        </div>
      <% end %>
```

then add a file **otp_verification.html.erb** into the **app/views/users/sessions** & into the **otp_verification.html.erb**, add the form for insert the OTP

```
     <%= form_for(@user, url: verify_otp_path, method: :post, data: { controller: 'otp-verification' }) do |f| %>
        <%= f.hidden_field :email, value: @user.email, name: "user[email]" %>
        <div class="form-outline mb-2">
          <%= f.label :otp, class: "form-label" %>
          <%= f.text_field :otp, class: "form-control", placeholder: "Enter OTP", value: '', pattern: "[0-9]{6}" %>
        </div>

        <!-- Password input -->
        <div class="form-outline mb-2" id="password-field" style="display:none;">
          <%= f.label :password, class:"form-label" %><br />
          <%= f.password_field :password, autocomplete: "current-password", class:"form-control",
          placeholder:"Enter password" %>
        </div>

        <div class="text-center text-lg-start mt-2 pt-2">
          <%= f.submit "Submit", class: "btn btn-primary", style: "padding-left: 2.5rem; padding-right: 2.5rem;" %>
        </div>
      <% end %>
```


add the stimulus controller by

```
rails generate stimulus otp_verification
```

this will generate the controller in **app/javascript/controllers**

in **app/javascript/controllers/otp_verification_controller.js**

```
import { Controller } from "@hotwired/stimulus"

// Connects to data-controller="otp-verification"
export default class extends Controller {
  static targets = ["passwordField"];

  connect() {
    console.log("OTP Verification method")
    this.hidePasswordField();
  }

  showPasswordField() {
    this.passwordFieldTarget.style.display = "block";
  }

  hidePasswordField() {
    this.passwordFieldTarget.style.display = "none";
  }

  onOtpChange(event) {
    const otpValue = event.target.value;
    if (otpValue.length === 6) {
      this.showPasswordField();
      // Trigger a Turbo Stream to replace the password field div
      const frame = document.querySelector("[data-turbo-frame='password-frame']");
      TurboStreams.visit(frame.getAttribute("id"));
    } else {
      this.hidePasswordField();
    }
  }
}
```


in **config/routes.rb**

```
  devise_scope :user do
    get '/otp_verification', to: 'users/sessions#otp_verification', as: :otp_verification
    post '/verify_otp', to: 'users/sessions#verify_otp', as: :verify_otp
  end
```

and the last one **restart your server**



