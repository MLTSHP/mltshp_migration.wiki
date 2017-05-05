### Setup / Configuration

* [ ] Reconfigure for production site versus staging `s/new\.//g`
* [x] Restore view stats from summary data
* [x] Finish Stripe setup
    - [x] identify any new subscription options
    - [x] identify any custom payment options (donations, etc.)
    - [x] Bank account
* [x] Install letsencrypt SSL cert to [NodeBalancer](https://deliciousbrains.com/lets-encrypt-https-linode-nodebalancer/)
* [x] ["new" instance of site](http://new.mltshp.com/) for testing purposes
* [x] Database export from MLKSHK
* [x] Complete S3 copy of MLKSHK to MLTSHP
* [x] ~Create~ and install new Twitter API keys using MLTSHPHQ Twitter account
* [x] [Determine license](https://github.com/MLTSHP/mltshp/issues/1) for Github project
* [x] CDN service configured (Cloudflare + Varnish cache at Linode)
* [x] Put something on our [Tumblr blog](https://mltshphq.tumblr.com/)

### Development

* [x] Refresh site graphics for Retina resolution and licensed character art.
* [x] Update terms of service
* [x] Fix view stats for members
* [x] Update site design to be more mobile friendly (responsive design).
* [x] New user onboard process - on logging in with a user that existed in MLKSHK, offer to restore their content.
* [x] Lock down site so only authenticated users can view it. Perhaps allow limited access to (not sure if this is available to completely anonymous visitors or to people who create an account but haven't subscribed yet):
    - popular page
    - first page of each shake / user page (still need to allow this)
* [x] Setup continuous integration tests with Travis CI
* [x] Merge [new browser plugin binaries pull request](https://github.com/MLTSHP/mltshp/pull/8)
* [x] Decide on vocabulary for site ("shake" vs "shop") -- we're sticking with "shake"
* [x] Configure app for [newrelic](https://rpm.newrelic.com/accounts/1598115/applications/setup#)
* [x] Configure Docker Cloud for automated Docker image builds

### Operations

* [ ] Point "mltshp.com" to Linode NodeBalancer (do this last!)
* [x] Documentation for site operations - [https://gitlab.com/mltshp/deployment/wikis/run-book]()
    - [x] Database restore process (doc: use Linode's backup restore process from their automated daily backup)
    - [x] Deployment process
    - [x] Rollback process
* [x] Make sure Linode availability alerts are going to the right people

## Post Launch

* [ ] Review the list of featured shakes
