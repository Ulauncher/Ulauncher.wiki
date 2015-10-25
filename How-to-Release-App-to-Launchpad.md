A routine to build and deploy Ulauncher:

1. Change version in `setup.py`
1. Run `debchange` and create a new entry
1. Specify `trusty` as a target distibution
1. Run `./create_deb`
1. Go to `/tmp/ulauncher_deb`
1. Do `dput ppa:agornostal/ulauncher ulauncher_x.y.z_source.changes`
1. Open Launchpad website and copy compiled binaries to other distributions like `vivid` or `wily`

Check out [make-ppa](https://github.com/dainnilsson/scripts/blob/master/make-ppa) script to automate deployment.