# mago-crm-deploy

Build harness only, no application source.

iPhone: `gh workflow run build-ios.yml -R orbit-sketch/mago-crm-deploy --ref ios -f profile=preprod -f ref=preprod`
hands the commit to Xcode Cloud (branch `xcode-cloud`), which sends the app to TestFlight and to the private build storage.
