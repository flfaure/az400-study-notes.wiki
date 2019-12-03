# Visual Studio Mobile Center. 
Visual Studio App Center is mission control for apps. App Center brings together multiple services commonly used by mobile developers into an integrated cloud solution. Developers use App Center to Build, Test, and Distribute applications. Once the app's deployed, developers monitor the status and usage of the app using the Analytics and Diagnostics services, and engage with users using the Push service.

- Continuous Integration
- Continuous Quality on Real Devices
- Continuous Learning for Growth
- Access to a large set of cloud-hosted devices to test apps

## Distribution Groups
A distribution group could be based on types of users such as beta testers or internal stakeholders, or based on different stages of the development cycle such as nightly build or staging. Invite testers to your groups with just an email address. When distributing a new release in App Center, you’ll select one of your distribution groups as the destination.

Distribution Groups are used to control access to releases. A Distribution Group represents a set of users that can be managed jointly and can have common access to releases. Example of Distribution Groups can be teams of users, like the QA Team or External Beta Testers or can represent stages or rings of releases, such as Staging.

## Run a UI Test
To run a UI test:

- Using the App Center Test CLI, upload your test suite automatically after completing a build.
- Once you generate a test upload shell command, add it to your app’s repo at the solution or project level.

## App Distribution Center
App Center Distribution is a tool for developers to release application binaries to their end user devices. The speed and integration capabilities make this tool perform admirably for release of pre-production or beta software to testing devices. App Center Distribution supports the distribution of application packages for iOS, Android, UWP, and macOS.

## Manage Target UI Test Device Sets
You can use App Center Build's Launch Test feature to run your latest successful build on a real device using App Center Test. Launching your app after each build validates that your latest build is working.

## Provision Tester Devices for Deployment
App Center supports the release of auto-provisioning capabilities, this enables iOS developers to spend more time creating and shipping great apps, rather than managing device provisioning. With the auto-provisioning capability, you no longer need to know the device IDs of testers, coworkers, or stakeholders when building a new beta version of your app for testing. App Center integrates this capability directly into the install portal, so you can automate the distribution process and enable testers and team members to install your app with one click.

All you need to get started with auto-provisioning is an ad-hoc provisioning profile and a production certificate, both of which are created in the Apple Developer portal, to produce a signed app ready for our distribution service.

## Types of Distribution Groups
- Private Distribution Groups: By default, for invited testers
- Public Distribution Groups: Public link to access te release without signing
- Shared Distribution Group: Shared distribution groups are private or public distribution groups that are shared across multiple apps in a single organization