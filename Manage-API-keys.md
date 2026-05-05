All Incident Management APIs require an API key. You can manage existing keys using the [User Management API](https://api.docs.moogsoft.com/docs/latest/branches/main/docs/User/Users-API-overview.md) or in the Incident Management UI navigate to the ****Settings**** > ****API Key Management**** page.

# Important Notes
* You can only create API keys for yourself, both in the UI and via API. While one user can create API keys for use by another user, those keys will always be owned by the key creator.
* To obtain an API key to use with the Incident Management API documentation, you must first generate an API key in your Cloud instance.
* Users do not have API keys by default. You must create a key for yourself before you can use an API or API-based integration.
* You can retrieve and view information about an API key, but you cannot access the key itself. The key is visible only when the key's owner first creates it.
* Each API key is associated with the user who created that key. Users with Edit (Full Access) permission for User can create API keys.
* You can create multiple keys for yourself. This is a good practice if you want multiple keys for different uses, such as using a separate API key for each data stream when setting up multiple inbound integrations.
* The operations available to you depend on your role and permissions. If you have Operator permissions, you can view correlations by sending a GET to the correlations API endpoint. However, you cannot create correlations by sending a POST. See [Manage Incident Management users and user roles](https://docs.moogsoft.com/moogsoft-cloud/en/user-management.html).
* To retrieve information that belongs to other users, such as saved views, you must have Edit (Full Access) permission to the instance.
* Your user permissions limit the permissions you can assign to an API key. You cannot create an API key with greater permissions than those assigned to your user through roles and group membership.
* If you create an integration using an API endpoint, you must use an API key with Edit (Full Access) to the Integrations feature for the POST request which creates the integration. The API key the integration uses can have any permissions. We suggest View (Read Only) access to Integrations, or you can create an API key with no permissions [using the API](https://api.docs.moogsoft.com/docs/latest/branches/main/4c1d78157617d-create-a-new-api-key).
* ServiceNow requires an API key with greater permissions than other integrations. For more information, see [API key permissions for the outbound ServiceNow integration](https://docs.moogsoft.com/moogsoft-cloud/en/api-key-permissions-for-the-outbound-servicenow-integration.html) for specific information.

# Create an API Key

1. In Incident Management, navigate to ****Settings**** > ****API Key Management****.
1. Click ****Add API Key**** at the top right of the page.
1. Use the fields provided to add a name (required) and a description (optional) for the new key.
1. Click ****+Add Permission****. Consider the feature areas that you plan to access using this key and select the feature areas accordingly.
1. Click ****Add****.
1. In the Permissions list, choose whether the selected permissions provide Read Only or Full Access. Note that GET requests only require Read Only access, while POST, PATCH, and DELETE requests require Full Access. The API key has No Access for any features not explicitly selected.
1. Click ****Add API Key****.

> [!Note] 
> Copy and save the key in a secure text file immediately after you create the key. This is the only time you can view the key directly in the Incident Management UI.

To see an example of creating an API key via API, see [Create an API Key](https://api.docs.moogsoft.com/docs/User/Examples/Create-API-key.md).

# Revoke API Keys

1. Navigate to ****Settings**** > ****API Key Management****.
1. Click the key you want to revoke.
1. In the dialog box that opens, click ****Revoke This Key****.

Confirm your selection by clicking ****Revoke**** again.

In about five minutes the key will be revoked and will no longer provide access.

# Rotate API Keys for Deleted Users

When a user is deleted, any API keys created by that user stay in the system. Retaining the old key in this way makes it possible for your organization to create a new key for a valid user as a replacement without losing access to key integrations or scripts.

Removing the old key and replacing it with a new key is highly recommended, as an API key is a credential for accessing Incident Management. An administrator or owner can perform the following key rotation procedure:

1. Create a new key in Incident Management.
1. Apply the new key to the third-party tool or script, replacing the key associated with the deleted user.
1. Delete the old key.