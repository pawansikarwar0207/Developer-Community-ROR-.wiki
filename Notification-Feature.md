firstly we have create the migration for that - 

run
```
rails g model Notification item:references{polymorphic} user:references viewed:boolean
```

it will generate this - 
```
class CreateNotifications < ActiveRecord::Migration[7.0]
  def change
    create_table :notifications do |t|
      t.references :item, polymorphic: true, null: false
      t.references :user, null: false, foreign_key: true
      t.boolean :viewed, null: false, default: false

      t.timestamps
    end
  end
end

```

then run **rails db:migrate**

in **_header.html.erb**
```
        <li>
            <%= link_to notifications_path, class: "btn btn-primary position-relative" do %>
                <i class="fa-solid fa-bell fa-lg"></i>
                <% if current_user.unviewed_notifications_count > 0 %>
                  <span class="position-absolute top-0 start-100 translate-middle badge rounded-pill bg-danger">
                    <%= current_user.unviewed_notifications_count > 0 ? current_user.unviewed_notifications_count : '0' %>
                    <span class="visually-hidden">unread messages</span>
                  </span>
               <% end %>   
            <% end %>
          </li>
```
in **user.rb** - 

```
  has_many :notifications
  
  def unviewed_notifications_count
    self.notifications.unviewed.count
  end
```
create the folder of **notifications** into the views
and in **app/views/notification** add the file in the name of **_count.html.erb** - 

into **_count.html.erb**  - 

```
<div id="notifications_count">
  <% if count > 0 %>
    <span class="badge bg-danger rounded-pill">
      <%= count > 9 ? "+9" : count %>
    </span>
  <% end %>
</div>
```
into **app/models/application_record.rb**
```
scope :latest, ->{ order("created_at DESC") }
```
in **app/views/layouts/application.html.erb** - 

add this before the **yield**
```
   <% if user_signed_in? %>
      <%= turbo_stream_from dom_id(current_user, :broadcast_to) %>
    <% end %>
```

in **app/models/concerns** add a file of **notificable.rb**

into **notificable.rb**

```
module Notificable
  extend ActiveSupport::Concern

  included do
    has_many :notifications, as: :item, dependent: :destroy
    after_create_commit :send_notifications_to_users
  end

  def send_notifications_to_users
    if self.respond_to? :user_ids
      self.user_ids&.each do |user_id|
        Notification.create user_id: user_id, item: self
      end
    end
  end
end
```

in **post.rb** - 

```

  include Notificable

  # for notification
  def user_ids
    User.where(id: user.connected_user_ids).ids
    #User.all.ids
  end
```

now let's generate the **notifications_controller.rb**

run 
```
rails g controller notifications
```

into **notifications_controller.rb**

```
class NotificationsController < ApplicationController
  before_action :authenticate_user!

  def index
    @notifications = current_user.notifications.includes(:user, :item)
    @notifications.update(viewed: true)
  end

  def destroy
    @notification = current_user.notifications.find(params[:id])
    if @notification.destroy
      redirect_to notifications_path, alert: 'Notification was successfully destroyed.'
    end
  end

end

```

in **config/routes.rb**

```
resources :notifications, only: [:index, :destroy]
```

now add the file into **app/views/notifications** in the name of **index.html.erb**

in **app/views/notifications/index.html.erb** - 

```
<div class="container col-lg-10 mx-auto mt-3">
  <% if @notifications.present? %>
    <h2>Notifications</h2>
    <ul class="list-group" id="notifications">
      <%= render @notifications %>
    </ul>
  <% else %>
    <h3>No notification is present!</h3>
  <% end %>
</div>
```

now add the file into **app/views/notifications** in the name of **_notification.html.erb**

in **app/views/notifications/*_notification.html.erb** - 
```
<li class="fs-5" id="<%= dom_id(notification) %>">
  <%= render "notifications/#{notification.item_type.downcase}", notification: notification %>
</li>
```
now add the file into **app/views/notifications** in the name of **_post.html.erb**

in **app/views/notifications/*_post.html.erb** -
```
<p class="text-dark">
  <%= notification.item.user.name %> just <b>posted : </b>
  <%= link_to notification.item.title, notification.item, style: "text-decoration:none;" %>
  <%= link_to "Mark as Read", notification, data: { turbo_method: :delete, turbo_confirm: "Are you sure you want to mark this notification as read?" }, class: "text-danger" %>
</p>

```

in **notification.rb** - 
```
class Notification < ApplicationRecord
  belongs_to :item, polymorphic: true
  belongs_to :user

  scope :unviewed, -> { where(viewed: false) }
end
```

in **like.rb** - 

```
class Like < ApplicationRecord
  belongs_to :user
  belongs_to :post

  include Notificable

  # for notification
  def user_ids
    User.where(id: user.connected_user_ids).ids
    #User.all.ids
  end


end
```

now create the file in the name of **_like.html.erb** into the **app/views/notifications**
and in **_like.html.erb** - 

```
<p class="text-dark">
  <%= notification.item.user.name %> just <b>liked : </b>
  <%= link_to notification.item.post.title, post_path(notification.item.post), style: "text-decoration:none;" %>
  <%= link_to "Mark as Read", notification, data: { turbo_method: :delete, turbo_confirm: "Are you sure you want to mark this notification as read?" }, class: "text-danger" %>
</p>
```

in **comment.rb** -

```
class Comment < ApplicationRecord
  
  belongs_to :user
  belongs_to :commentable, polymorphic: true

  validates :title, presence: true

  
  include Notificable

  # for notification
  def user_ids
    User.where(id: user.connected_user_ids).ids
    #User.all.ids
  end
  
end
```

now create the file in the name of **_comment.html.erb** into the **app/views/notifications**
and in **_comment.html.erb** - 

```
<p class="text-dark">
  <%= notification.item.user.name %> just <b>commented on : </b>
  <% if notification.item.commentable && notification.item.commentable_type == "Post" %>
    <%= link_to notification.item.commentable.title, post_path(notification.item.commentable), style: "text-decoration:none;" %>
  <% elsif notification.item.commentable && notification.item.commentable_type == "SomeOtherModel" %>
    <%= link_to notification.item.commentable.title, some_other_model_path(notification.item.commentable), style: "text-decoration:none;" %>
  <% else %>
    Commentable not found
  <% end %>
  <%= link_to "Mark as Read", notification, data: { turbo_method: :delete, turbo_confirm: "Are you sure you want to mark this notification as read?" }, class: "btn btn-outline-danger btn-sm mx-4 fw-bold" %>
</p>
```


and **don't forgot to restart your server**




