<table>
  <tr>
    <th>Problem description</th>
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
  <tr>
    <td>
       <code>invalid_client: AADSTS650057: Invalid resource. The client has requested access to a resource which is not listed in the requested permissions in the client's application registration. Client app ID: 6070a4e4-56eb-4c93-b889-56955b9d95d8(Zapp.ie). Resource value from request: https://api.powerapps.com. Resource app ID: 475226c6-020e-4fb2-8a90-7a972cbfc1d4. List of valid resources from app registration: 00000003-0000-0000-c000-000000000000.</code>
    </td>
    <td>
      <ol>
        <li>Navigate to <a href="https://portal.azure.com">Azure Portal</a></li>
        <li>Go to <b>App registrations</b> and <b>All applications</b> and search for the application with the Client app ID given in the error.</li>
        <li>Open the app registration, and open <b>API registrations</b>.</li>
        <li>Add the <b>PowerApps runtime service</b>.</li>
        <li>Grant Admin consent.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td valign="top">
      You receive the following error when you try to deploy the bot:<br/><br/>
<code>Failed to Execute lifecycle deploy due to failed action: cli/runNpmCommand. ScriptExecutionError:Unable to execute script action.. Env output: {}</code>
    </td>
    <td valign="top">
       <ol>
         <li>Delete the <code>nodule_modules</code> folder. From the command line you can run <code>Remove-Item -Recurse -Force node_modules</code></li>
         <li>Delete <code>package-lock.json</code> file. From the commmand line you can run <code>Remove-Item -Force package-lock.json</code></li>
         <li>Run <code>npm install</code></li>
       </ol>
    </td>
  </tr>
  <tr>
    <td valign="top">
      You cannot see the bot in Teams
    </td>
    <td valign="top">
      Ensure that the <code>Provision</code> and <code>Publish</code> steps have been run in VS Code Teams Extension.<br/><br/>
      Go to <a href="https://admin.teams.microsoft.com/">Teams Administration</a> and ensure your app has been published and is not blocked.</br/><br/>
    </td>
  </tr>
  <tr>
    <td valign="top">
      Failed to parse URL from undefined/usermanager/api/v1/users?extra={"aadObjectId":"aaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaaaa"}
    </td>
    <td valign="top">
      The environment variables are not available.
    </td>
  </tr>
  <tr>
    <td valign="top">
      You receive the following error when you try to provision the bot:<br/><br/>
      <code>(×) Error: coordinator.ResourceGroupNotExistError: The resource group 'rg-Zapp5db0f0-dev' cannot be found in subscription '00000000-0000-0000-0000-000000000000'.</code>
    </td>
    <td valign="top">
      This can occur if you try to delete a previous installation, and the resource group no longer exists. To restore the resource group, you can run:<br/><br/>
      <code>az group create --name rg-Zapp5db0f0-dev --location "UK South" --subscription 00000000-0000-0000-0000-000000000000</code>
      <br/><br/>
      Delete the <code>localConfig</code> file and run the provisioning again.
    </td>
  </tr>
  <tr>
    <td valign="top">Uploading customised apps is not allowed.</td>
    <td valign="top">
      <ol>
        <li>Open a web browser and go to the Microsoft Teams admin center.</li>
        <li>Sign in with your admin credentials.</li>
        <li>In the left-hand navigation pane, go to Teams apps.</li>
        <li>Click on Manage apps.</li>
        <li>In the Manage apps section, click on Actions > Org-wide app settings.</li>
        <li>Ensure <b>Let users install and use available apps by default</b> is switched on.</li>
      </ol>
    </td>
  </tr>
  <tr>
     <td valign="top">When trying to publish the app in the Microsoft Teams Admin, you see:<br/><br/>
       <code>We can't get details related to this app. Try again. If you continue to have problems, contact Microsoft.</code><br/><br/>
       Or in the console you see:<br/><br/>
       <code>safeFunc() unexpected failure in onInvoke: TypeError: Cannot read properties of undefined (reading 'stagedAppEntitlement') at TypeError: Cannot read properties of undefined (reading 'stagedAppEntitlement')</code>
     </td>
     <td valign="top">The error message indicates that there is an issue with reading a property (stagedAppEntitlement) that is undefined. This could be due to a misconfiguration in your app manifest or an issue with the environment variables not being correctly loaded.</td>
  </tr>
  <tr>
    <td valign="top">You see <code>Failed to load</code> when running commands on a local bot</td>
    <td valign="top">⁠Remove the <code>BOT_ENDPOINT</code>, <code>BOT_DOMAIN</code> and <code>BOT_ID</code> from <code>.env.local</code> and try again.</td>
  </tr>
  <tr>
    <td valign="top">When trying to run the React web app, you receive<br/><br/>
<code>chroma__default.default.scale is not a function
TypeError: chroma__default.default.scale is not a function</code>
    </td>
    <td valign="top">
      <ol>
        <li>Clear the browser cache.</li>
        <li>Rebuild the node_module folder running:<br/>
<pre><code>Remove-Item -Recurse -Force node_modules
Remove-Item -Force package-lock.json
npm install</code></pre></li>
      </ol>
    </td>
  </tr>
</table>
