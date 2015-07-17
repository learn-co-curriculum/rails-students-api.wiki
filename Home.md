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
  - Build out the `index` action and the `show` action.

#### Testing using `cURL`
  - Test using `cURL`; explain to students what `cURL` is (just GET and POST requests from your command line).

#### Filtering & Sorting
  - Build a filter by gender.
  - Build a sort by age.

## Simple PUT, POST, DELETE Requests

#### Create, Update, and Destroy

#### Using Strong Params

#### Testing Note

## Nested API Structure

#### Add StudentsController to Library API