<table>
  <tr>
    <th>Issue</th>
    <th>Resolution</th>
  </tr>
  <tr>
    <td valign="top">
      When trying to purchase a <code>Microsoft 365 Business Basic</code> license you receive <code>Please try again in a few minutes. We are unable to complete the verification check on your payment method at this time</code>
    </td>
    <td valign="top">
      According to Microsoft:<br><br>
<i>For this, this error is generally just created an account, the company information is still being verified. For this, you need to contact billing support team to provide company information - name, address, phone, email, etc. After do a verification, this can be unlocked. For contacting, please refer to Get support - <a href="https://learn.microsoft.com/en-us/microsoft-365/admin/get-help-support?view=o365-worldwide">Microsoft Support</a>.</i><br><br>Possible solutions:<br><br>

1. Wait 24 hours for the accounts team to verify your account.
1. If you already have a billing tenant (such as in another tenant), you could trying copying your tenant ID from there (see [Learn more about associated billing tenants](https://learn.microsoft.com/en-gb/azure/cost-management-billing/manage/find-tenant-id-domain) and into the [Microsoft Admin Portal](https://admin.microsoft.com/) by going to `Billing` > `Billing account` and selecting `Add an associated billing tenant` (give your tenant a display name of "Bens Dev" for example when sending the request). You will need to copy/paste the request link for it to be approved. Ensure that is says `Active` for `Provisioning`.
1. If you sign-up as a business, check your company name, VAT number, company address and VAT registration number are are correct in `Billing` > `Billing accounts` section.
1. Edit your card details and try again.
    </td>
  </tr>
  <tr>
    <td valign="top">
      Unable to deploy bot.
    </td>
    <td valign="top">
      <p>Ensure that custom app uploads are allowed:</p>
<ol>
      <li>Login to <a href="https://admin.teams.microsoft.com/dashboard">Microsoft Teams Administration</a> using the global administrator account you created above.</li>
      <li>Go to <code>Teams apps</code> &gt; <code>Setup Policies</code> &gt; <code>Global</code>.</li>
      <li>Make sure that Toggle for <code>Upload custom apps</code> is in <code>On</code> position.</li>
      <li>Click <code>Save</code> and your test tenant can permit custom app upload.</li>
</ol>
      <p>Try deleting the following files and trying again:</p>
<ol>
      <li><code>build</code> &gt; <code>aad.manifest_local.json</code></li>
      <li><code>env\.env.local</code></li>
      <li><code>env\.env.local.user</code></li>
      <li><code>.localConfigs</code></li>
</ol>
      <p>Try incrementing the <code>version</code> number in <code>appPackage\manifest.json</code></p>
      <p>Try closing and re-opening VS Code.</p>
    </td>
  </tr>
</table>
