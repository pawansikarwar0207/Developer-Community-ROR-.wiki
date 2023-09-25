Welcome to the Login using OTP

First add the otp field into the users

run -
`add_field_to_user otp:string`

with the help of this, it will generate the migration -
 
class AddOtpToUsers < ActiveRecord::Migration[7.0]
  ```
    def change
      add_column :users, :otp, :string
    end
  ```
end

run `rails db:migrate`
