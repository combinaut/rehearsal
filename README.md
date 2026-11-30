# Rehearsal

Rehearsal is a Rack Middleware gem that allows model changes to be previewed without persisting them to the database.
It achieves this by intercepting the original update request and spawning a second request to Rails for a preview,
wrapping both in a single database transaction that is rolled back after the preview is generated.

## Installation

Add the gem to your Gemfile:

```ruby
source "https://rubygems.pkg.github.com/combinaut" do
  gem "combinaut_rehearsal"
end
```

Installing from GitHub Packages requires a token with `read:packages`.

## Setup

This gem is middleware and needs to be injected manually to ensure it sits in the correct order within your middleware stack.

e.g. in application.rb:

```
require 'rehearsal/middleware'

config.middleware.use Rehearsal::Middleware
```

Since Rehearsal makes additional calls down the middleware stack, typical usage is to insert it before any middleware that modifies incoming requests.

### trigger

The trigger defines a proc that enables the rehearsal mechanism for the request. Keep in mind the request has not yet
reached Rails itself, and won't have data from `ApplicationController`.

```ruby
# This is the default trigger, but you can override it with any proc you want
Rehearsal::Configuration.trigger = ->(request) {
  request.params['rehearsal'] == 'true'
}
```

### preview_url

The preview url is the path of the second request which will show the preview of the changes made in the first request.
The preview url may be defined in the following ways:

- as a param, i.e. `params[:preview_url]` This method overrides all other methods of setting the url
- as a proc, e.g. `Rehearsal::Configuration.preview_url = ->(controller) { controller.my_preview_url }`
- as a symbol, e.g. `Rehearsal::Configuration.preview_url = :some_method` The method will be called on the controller the update request is sent to
- as a value, e.g. `Rehearsal::Configuration.preview_url = '/my_previews'`

NOTE: If left blank, the preview url will be determined from the response of the update request. If that request returns
a redirect, the redirect chain will be followed until the response is not a redirect.

### redirect_limit

The number of allowable redirects can be configured in order to defend against an infinite redirecting bug. This is
defaulted to a sane value, but can be adjusted as necessary.

```ruby
Rehearsal::Configuration.redirect_limit = 3
```

## Response Headers

Since the request is redirected internally to the preview url, the browser will show the original request url.
Rehearsal injects a `rehearsal.preview_url` header into the response, setting it to the url of the final
preview url after redirection. A potential use case for this data is to rewrite the
browser url history so that when the response returns, it shows the url of the preview instead of the original request.

```erb
<%= tag(:meta, property: 'preview_url', content: request['rehearsal.preview_url']) %>
<script>
  window.history.replaceState(null, null, $('meta[property=preview_url]').attr('content'));
</script>
```

## Releasing

Releases are automated by release-please. Merging to `master` opens or updates a release PR. Merging that release PR tags the version and publishes the gem to <https://rubygems.pkg.github.com/combinaut>.

PRs are squash-merged, so the PR title becomes the commit message and must follow Conventional Commits:

| PR title starts with | Release |
| --- | --- |
| `fix:`, `perf:`, `revert:` | patch |
| `feat:`, `feature:` | minor |
| A type with `!` (e.g. `feat!:`) or a `BREAKING CHANGE:` footer in the squash commit message. Check the commit title and message in the merge dialog: for a one-commit PR GitHub may use the commit title, not the PR title | major (from 0.x to 1.0.0) |
| `chore:`, `docs:`, `ci:`, `test:`, `refactor:`, `style:`, `build:` | no release on its own |
| other non-breaking types | no release |

If publishing fails and the version is missing from GitHub Packages, run the CI/CD workflow from `master` (Actions → Run workflow) with the exact existing release tag.
