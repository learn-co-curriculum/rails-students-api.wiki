# API Design Lecture Notes

## Students Will Be Able To

## API Design Basics

#### RESTful Practices
  
  - Go over RESTful routing and resources.
  - Touch on what an associative route would look like. For example, a route that shows all Students for a Cohort with id of 1 would probably look like `/cohorts/1/students`.

#### Model Names
  
  - Mention that names should be nouns and not verbs.
  - Routes should be plural, rather than singular.

## Simple GET Requests

#### `Index` and `Show`

  - Start building out a Flatiron Library API. In the end, it will have Students and Books. Students and Books are a `has_many` to `has_many` relationship.
  - Start with the Student resource. Students have name, age, and gender attributes.
  - Build out the `index` action and the `show` action. Return a JSON object with a message if the id is invalid.

#### Testing using `cURL`

  - Test using `cURL`; explain to students what `cURL` is (just GET and POST requests from your command line).

#### Filtering & Sorting

  - Filters and sorts for the `index` action use query strings.
  - Build a filter by gender.
  - Build a sort by age.

## Simple PUT, POST, DELETE Requests

#### Create, Update, and Destroy

  - Build out the `create`, `update`, and `destroy` actions.
  - Return status code 201 for `create` and 202 for `update` and `destroy`.
  - For `update` and `destroy`, return a JSON object with a message if the id is invalid.

#### Using Strong Params

  - Mention that you need to use strong params for mass assignment in `create` and `update`, as always.

#### Testing Note

  - In order to test, you need to change `protect_from_forgery with: :exception` to `protect_from_forgery with: :null_session`

## Nested API Structure

#### Add BooksController to Library API

  - Getting this to work should only take a second, given the fact that StudentController should work. It's the same code.
  - Set up the `has_many` to `has_many` association, as well as the `StudentBook` join table/model.
  - Set up nested routes for `/books/1/students` and `/students/1/books`.

## Labs

  - [Write Your Own API in Rails](https://github.com/learn-co-curriculum/rails-students-api)
