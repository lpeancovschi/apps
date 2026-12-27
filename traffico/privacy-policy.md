---
layout: policy
title: Privacy Policy
app: "Traffico: HTTP & API Client"
source_id: "d9930f7a1f2886f9"
---
Last updated: December 26, 2026

This policy covers Traffico: HTTP & API Client for Mac.

We do not collect any data from Traffico. The app has no account, no advertising, no analytics and no tracking, and we do not run a server for it. Your work is stored on your Mac, and your requests go to the servers you choose.

## What is stored on your Mac

Traffico keeps your work in its own folder on your Mac.

- **Collections, environments and settings** are ordinary files that are not encrypted. Before saving collections and environments, Traffico moves the passwords, API keys, secret keys and tokens in the Auth tab, variables you mark as secret, and common sign-in headers such as Authorization and Cookie to your Mac’s Keychain. It cannot recognize a secret that you type somewhere else, such as in a web address, a request body, a script or an ordinary variable. Those stay in the files, as do user names and client or access key IDs. Replies you save as examples are part of the collection, so they are not encrypted.
- **History, cookies and open tabs** are encrypted with a key kept in your Keychain. History holds your requests and the replies, including any personal data in them. It keeps the last 500 requests unless you change the number in Settings, and leaves out reply bodies larger than 1 MB. There is no time limit.

Traffico does not sync this data. If you back up your Mac, the backup may include it.

## Requests you send

When you send a request, open a live connection, get a sign-in token or run a collection, Traffico contacts the addresses you entered. It sends what you put in the request, including files you attach and matching saved cookies. Like any internet connection, this shows the server your IP address. Unless you set your own, the request also names the app as “Traffico/1.0”.

Redirects can lead to other servers. If your Mac or Traffico is set to use a proxy, requests can pass through it. Requests to http:// addresses are not encrypted on the way. The servers and proxies you use handle your data under their own policies.

If you view a reply as a web page in the preview, Traffico may load pictures and other content from the websites that the page names. Those websites can see your IP address. Scripts in the page do not run.

## Scripts

Scripts that you write or import run on your Mac in a separate process that has no direct access to your files or the network. A script can read and change the variables available to its request, including secret ones, can read the request, its reply and the cookies saved for that address, and can ask Traffico to send requests to any address. Check scripts from other people before you run them.

## Signing in to other services

If you use OAuth 2.0 with a sign-in page, that page opens in your browser or in a sign-in window from macOS. Traffico receives the reply and exchanges it for a token with the service you chose. It does not see the password you type on that page.

## Local servers

The mock server and the receiver for sign-in replies accept connections from your own Mac only. The mock server runs when you start it, and starts again with Traffico if it was running when you quit.

## Files and the clipboard

Traffico opens only the files you choose or drop on it, and remembers access to files you attach to requests. It reads the clipboard when you paste. When you upload files in a form, Traffico makes a temporary unencrypted copy and deletes it after sending. If the app stops unexpectedly, that copy can stay behind.

Files you export are not encrypted. Collection and environment exports leave out the secrets that Traffico recognizes, unless you choose to include them in a collection. HAR exports leave out common sign-in headers and cookies. Secrets in addresses, bodies, scripts or ordinary variables can still be in an export, and copied code or cURL commands contain your real passwords and tokens. Check them before you share.

## Apple

Traffico comes from the Mac App Store, which Apple runs under [Apple’s privacy policy](https://www.apple.com/legal/privacy/). Apple may give us download and sales figures, and crash reports if you chose to share them with developers. These do not tell us who you are.

## Subscriptions

Traffico Pro is an optional subscription that Apple sells and bills through the App Store. Apple handles your payment, and we never receive your payment details, name, email address or Apple Account.

To show the plans and unlock Pro, Traffico asks the App Store on your Mac for the plan names and local prices, the country of your App Store, and Apple’s record of your subscription: the plan, its purchase and expiry dates, whether it renews, and any refund. Traffico does not save this in its own files or send it to us or anyone else. macOS keeps its own copy, so that Pro also works offline.

You can manage or cancel your subscription in your App Store account settings.

## Children

Traffico does not collect data from anyone, including children.

## Deleting your data

You can delete collections, environments, history and cookies in the app at any time. Removing the app may leave its data on your Mac. To delete all of it, quit Traffico, delete the folder `~/Library/Containers/com.home.Traffico`, and delete the item “Traffico secrets” in the Keychain Access app.

## Changes to this policy

If this policy changes, we will update this page and the date at the top.

## Contact

Questions about privacy: [appcontactap@gmail.com](mailto:appcontactap@gmail.com)
