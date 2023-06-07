1. If you don't have one, make an account on https://rubygems.org/
1. If you are not already an owner, ask a current owner to add you (using the steps below under "Adding an owner")
1. Create a new pull request changing the version number in lib/blacklight/marc/version.rb.  Use "Release vX.X.X" as the commit message.
1. Once it is merged, run `rake release`.

# Adding an owner

1. `gem owner blacklight-marc # confirm that they are not on the list`
1. If they are not yet on the list, `gem owner blacklight-marc -a [email_address_of_new_owner]`
1. If the user does not yet have write access on the github repo:
  1. Go to the repo's settings.
  1. Choose the Collaborators and teams page
  1. Add the user

# Further reading

* [The release process for blacklight](https://github.com/projectblacklight/blacklight/wiki/How-to-release-a-version)