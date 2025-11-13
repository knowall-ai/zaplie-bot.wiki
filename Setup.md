## Microsoft development tenant

To sign up for a new single-license tenant for development purposes go to [Microsoft 365](https://www.microsoft.com/en-gb/microsoft-365/business/compare-all-microsoft-365-business-products) and choose `Microsoft 365 Business Basic - Trial`. NB In our experience "purchasing" a trial (your card details are still required) failed, and we needed to purchase a `Microsoft 365 Business Basic` license.

> If you receive `Please try again in a few minutes. We are unable to complete the verification check on your payment method at this time` see [Troubleshooting](https://github.com/knowall-ai/GetZapl.ie/wiki/Troubleshooting).

> If you created the tenant another way where you logged in with your personal Microsoft account, go to the [Azure Admin Portal](https://portal.azure.com) and log in with your personal account and create a new account (e.g. `firstname.lastname@tenantname.onmicrosoft.com`) and grant it `Global Administrator` and `Global Billing` roles.

Confirm the account has a `Microsoft 365 Business Basic` license by going to [Microsoft Admin Portal](https://admin.microsoft.com/) and going to `Users` > `Active Users` (it shouldn't say `Unlicensed`). If needed purchase a license for the account, go to `...` > `Manage product licenses` > `Buy products` > `All products` > `Microsoft 365 Business Basic` and complete the purchase.

To be able to deploy and run the bot, you need to enable uploading custom app in Teams:

1. Login to [Microsoft Teams Administration](https://admin.teams.microsoft.com/dashboard) using the global administrator account you created above.
1. Go to `Teams apps` > `Setup Policies` > `Global`.
1. Make sure that Toggle for `Upload custom apps` is in `On` position.
1. Click `Save` and your test tenant can permit custom app upload.

## LNbits

If you prefer to develop against your own LNbits instance, or require an instance for production:

1. Login to [My LNbits](https://my.lnbits.com)
1. Click `New instance`.

### User Manager extension

To install `User Manager`:

1. Login with `Super User` to your LNbits instance.
1. Go to `Manage` > `Extensions` and select `All` and search `User Manager`.
1. For the `User Manager` click `Manage` and `Install` the latest version.

### Nostr Market extension

The Nostr Market extension is used for the rewards. To install `Nostr Market`:

1. Login with `Super User` to your LNbits instance.
1. Go to `Manage` > `Extensions` and select `All` and search `Nostr Market`.
1. For the `Nostr Market` click `Manage` and `Install` the latest version.