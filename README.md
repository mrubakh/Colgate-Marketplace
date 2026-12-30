# Colgate Marketplace

A campus marketplace where Colgate University students can list, search, and buy items from each other. Built by a student team in fall 2020.

`Ruby on Rails 6` `Google sign-in` `RSpec` `Cucumber` `Capybara` `Bootstrap`

## What it does

- **Sign in with Google**, through OmniAuth and Devise
- **List items** with a photo, price, category, and delivery option, and edit, unlist, or relist them later
- **Search** by name, description, or category, with autocomplete
- **Save favorites** to come back to
- **Contact a seller** with one click, which sends them an email

## Testing

The project follows behavior-driven development: user stories are written as Cucumber features in [`features/`](features), with RSpec tests for models, controllers, requests, and mailers in [`spec/`](spec).

```bash
bundle install
rails db:migrate
bundle exec rspec
bundle exec cucumber
```

## Status

This was a course project and is no longer hosted.
