### Setup / Configuration

* [x] ["new" instance of site](http://new.mltshp.com/) for testing purposes
* [x] Database export from MLKSHK
* [x] Complete S3 copy of MLKSHK to MLTSHP
* [ ] Finish Stripe setup
    - [ ] identify any new subscription options
    - [ ] identify any custom payment options (donations, etc.)
* [ ] Install letsencrypt SSL cert to [NodeBalancer](https://deliciousbrains.com/lets-encrypt-https-linode-nodebalancer/)
* [x] ~Create~ and install new Twitter API keys using MLTSHPHQ Twitter account
* [ ] Put something on our [Tumblr blog](https://mltshphq.tumblr.com/)
* [ ] Restore view stats from summary data; define better model for counting views
* [ ] Review the list of featured shakes
* [x] [Determine license](https://github.com/MLTSHP/mltshp/issues/1) for Github project
* [x] Determine need for CDN service (we need it to curb cost of S3 data transfers)
* [ ] Reconfigure for production site versus staging `s/new\.//g`

### Development

* [ ] New user onboard process - on logging in with a user that existed in MLKSHK, offer to restore their content.
* [ ] Lock down site so only authenticated users can view it. Perhaps allow limited access to (not sure if this is available to completely anonymous visitors or to people who create an account but haven't subscribed yet):
    - popular page
    - first page of each shake / user page
* [ ] Image hotlinking prevention (with allowance to certain whitelisted services - Slack, Google, etc)
* [x] Merge [new browser plugin binaries pull request](https://github.com/MLTSHP/mltshp/pull/8)
* [x] Decide on vocabulary for site ("shake" vs "shop") -- we're sticking with "shake"
* [ ] Merge [binfiles pull request](https://github.com/MLTSHP/mltshp/pull/4)
* [x] Configure app for [newrelic](https://rpm.newrelic.com/accounts/1598115/applications/setup#)
* [x] Configure Docker Cloud for automated Docker image builds
* [ ] Setup continuous integration tests with Travis CI

### Operations

* [ ] Documentation for site operations - [https://gitlab.com/mltshp/deployment/wikis/run-book]()
    - [x] Deployment process
    - [x] Rollback process
    - [ ] Database restore process
* [x] Make sure Linode availability alerts are going to the right people
* [ ] Point "mltshp.com" to Linode NodeBalancer (do this last!)
