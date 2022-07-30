## Usage

### Folder for clients:
Create a folder in your app for examples `api_clients` inside your `lib` directory. This will be the place where you will keep all... api clients.

### Create API client class:
For example you want to fetch and update Github repositoties, then you class may have a form like this:

```ruby
class GithubClient < ApiClient
  act_as_api_client for: :github
end
```

In case you want to provide and use authorization token for Github: 

```ruby
class GithubClient < ApiClient
  act_as_api_client for: :github,
                    with: {
                      token: <your_token>
                    }
end
```
btw, all values from `with` hash will be availabe in tour clients as instance variable `@options`

### Use it:
Let's fetch all repositories from Rails organization:

```ruby
github_client = GithubClient.new()

github_client.find('Rukomoynikov/tabled')
github_client.find_by(organization: 'rails')
github_client.where('rails', per_page: 100)
```

Voila.