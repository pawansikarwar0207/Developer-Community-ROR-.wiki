firstly we have to add the hidden field into the post, for that - 
```
rails g migration add_hidden_to_posts hidden:boolean
```

it will generate the migration - 
```
class AddHiddenToPosts < ActiveRecord::Migration[7.0]
  def change
    add_column :posts, :hidden, :boolean
  end
end
```
than run
```
rails db:migrate
```
into **app/models/post.rb**

```
  def hide
    update(hidden: true)
  end

  def unhide
    update(hidden: false)
  end

scope :hidden_posts, -> { where(hidden: true) }
```
into **app/controllers/posts_controller.rb**
```
  def hide
    @post = Post.find(params[:id])
    @post.update(hidden: true)
    redirect_to root_path, notice: 'Post is hidden'
  end

  def undo_hide
    @post = Post.find(params[:id])
    @post.update(hidden: false)
    redirect_to root_path, notice: 'Post is unhidden'
  end

  def toggle_hide
    @post = Post.find(params[:id])
    @post.update(hidden: !@post.hidden)

    respond_to do |format|
      format.json { render json: { hidden: @post.hidden } }
    end
  end
```

now generate the **stimulus** controller for hide_post, so run - 

```
rails g controller stimulus hide_post
```

into the **hide_post_controller.js**
```
import { Controller } from "@hotwired/stimulus"

// Connects to data-controller="hide-post"
export default class extends Controller {
  
  static targets = ["dialog", "undoButton"];

  connect() {
    console.log('hidden_undo_post connected!!')
    this.dialogTarget.style.display = "none";
  }

  hidePost(event) {
    event.preventDefault();
    const postId = this.data.get("postId");

    fetch(`/posts/${postId}/toggle_hide`, {
      method: "POST",
      headers: {
        "X-CSRF-Token": document.querySelector('meta[name="csrf-token"]').content,
        "Content-Type": "application/json",
      },
      body: JSON.stringify({ postId }),
    })
    .then((response) => response.json())
    .then((data) => {
      if (data.hidden) {
        this.showDialog();
      }
    });
  }
  
  undoHidePost() {
    const postId = this.data.get("postId");

    fetch(`/posts/${postId}/toggle_hide`, {
      method: "POST",
      headers: {
        "X-CSRF-Token": document.querySelector('meta[name="csrf-token"]').content,
        "Content-Type": "application/json",
      },
      body: JSON.stringify({ postId }),
    })
    .then((response) => response.json())
    .then((data) => {
      if (!data.hidden) {
        this.hideDialog();
      }
    });
  }

  showDialog() {
    this.dialogTarget.style.display = "block";
    this.undoButtonTarget.addEventListener("click", this.undoHidePost.bind(this));
  }

  hideDialog() {
    this.dialogTarget.style.display = "none";
  }

}
```

add the link for **hide** and **unhide** the post on index page
```
<div class="col-md-1 col-12 mt-2 mb-3 d-grid justify-content-end" data-controller="hide-post" data-hide-post-post-id="<%= post.id %>">
                    <%= link_to hide_post_path(post), method: :post, class: 'hide-post', title: 'hide-post', data: { action: "click->hide-post#hidePost" } do  %>
                      <i class="fa-solid fa-xmark"></i>
                    <% end %>  
                    <div class="hide-dialog" data-hide-post-target="dialog" style="display: none;">
                      <p>Post removed from your feed</p>
                      <p>Your feedback helps improve the feed.</p>
                      <%= link_to undo_hide_post_path(post), method: :post, class:"undo-hide-post", title: 'undo-post', data: { action: "click->hide-post#undoHidePost", hide_post_target: "undoButton" } do %>
                        <i class="fa-solid fa-rotate-left"></i>
                      <% end %>
                    </div>                
                  </div>
```

in **routes.rb** -
```
resources :posts do
    member do
      post 'hide'
      post 'undo_hide'
      post 'toggle_hide'
    end
  end
```

showing the hidden post on separate page - 

in routes.rb - 
```
get 'hidden_posts', to: 'posts#hidden'
```

in **_header.html.erb** - 
```
<%= link_to "Hidden Posts", hidden_posts_path %>
```
create a partial file into the posts in the name of **_hidden.html.erb**
in **app/views/posts/_hidden.html.erb** - 
```
<div>
  <%= link_to post_path(post), style: 'text-decoration:none;' do %>
    <h3 class="card-header"><%= post.title %></h3>
  <% end %>
  <p class="card-body"><%= post.description %></p>
  <%= link_to undo_hide_post_path(post), method: :post, class:"undo-hide-post btn btn-warning mx-3 mb-3", data: { action: "click->hide-post#undoHidePost", hide_post_target: "undoButton" } do %>
    <i class="fa-solid fa-rotate-left"></i> Undo
  <% end %>
</div>
```

create another file into the post in the name of **hidden.html.erb**
in **app/views/posts/hidden.html.erb** -
```
<div class="col-lg-10 mx-auto mt-3">
  <h3>Hidden Posts</h3>
  <% @hidden_posts.each do |post| %>
    <div class="card shadow mb-2">
      <%= render "posts/hidden", post: post %>
    </div>
  <% end %>
</div>
```
in **posts_controller.rb**
```
  def hidden
    @hidden_posts = Post.hidden_posts
  end
```

and **don't forget to restart your server**