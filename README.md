# cPanel / WHM for MyBill

cPanel / WHM server module for MyBill: create, suspend, unsuspend and terminate accounts, change packages, change passwords, report usage, sign in to the control panel, change the primary domain and run shell commands, automatically.

This is the official cPanel / WHM server module for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

## What it does

- Create accounts
- Suspend accounts
- Unsuspend accounts
- Terminate accounts
- Change packages
- Change passwords
- Report disk and bandwidth usage
- Single sign-on into the control panel
- Change the primary domain
- Shell access

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **cPanel / WHM** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the cPanel / WHM credentials below.

### Per-product settings

| Setting | Type | Required |
| --- | --- | --- |
| WHM Package Name | text | Yes |
| Dedicated IP | checkbox | No |
| Create as reseller | checkbox | No |

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-cpanel/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
