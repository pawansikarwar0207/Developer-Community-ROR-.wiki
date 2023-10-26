First we create the post model  -
```
rails g model post title:string description:text user:references
```
it will create this - 

class CreatePosts < ActiveRecord::Migration[7.0]
 def change
    create_table :posts do |t|
      t.string :title
      t.text :description
      t.references :user, null: false, foreign_key: true

      t.timestamps
    end
  end
end


then run
```
rails db:migra