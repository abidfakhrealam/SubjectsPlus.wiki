# Staff Sign-in (Microsoft, Google, SAML, SIP2)

Configured in `config.php` with `$sp_auth_providers` (examples in `config-default.php`). The login page shows one
button per provider. **Only existing, active staff accounts with the same email can sign in** — add people in
*Admin → Users* first. Throttling and the Audit Log apply to every method.

* `$sp_auth_allowed_domains = array('library.edu');` — only these email domains.
* `$sp_auth_local = FALSE;` — hide the email + password form once single sign-on works.
* Redirect (callback) address everywhere: `https://library.edu/control/auth.php`. HTTPS is required.

## Microsoft Entra ID

Entra admin centre → App registrations → New registration (single tenant, Web redirect URI above) →
Certificates & secrets → New client secret.

```php
array('id'=>'microsoft','type'=>'oidc','label'=>'Sign in with Microsoft',
      'issuer'=>'https://login.microsoftonline.com/<tenant id>/v2.0',
      'client_id'=>'<application id>','client_secret'=>'<secret>'),
```

## Google Workspace

Cloud console → OAuth consent screen (*Internal*) → Credentials → OAuth client ID (*Web application*).

```php
array('id'=>'google','type'=>'oidc','label'=>'Sign in with Google','issuer'=>'https://accounts.google.com',
      'hosted_domain'=>'library.edu','client_id'=>'…','client_secret'=>'…'),
```

## SIP2 (Koha or any ILS)

```php
array('id'=>'koha','type'=>'sip2','label'=>'Library account','host'=>'ils.library.edu','port'=>6001,
      'tls'=>TRUE,'sip_login'=>'subjectsplus','sip_password'=>'…','institution'=>'MAIN'),
```

Without emails in the ILS: `'email_from'=>'barcode','email_suffix'=>'@library.edu'`.

## SAML / Shibboleth

Protect only the return page with `mod_shib` or `mod_auth_mellon`:

```apache
<Location /control/auth-saml.php>
    AuthType shibboleth
    ShibRequestSetting requireSession 1
    Require shib-session
</Location>
```

```php
array('id'=>'sso','type'=>'saml','label'=>'University single sign-on','login_url'=>'/Shibboleth.sso/Login',
      'email_attribute'=>'mail','trust_server_variable'=>TRUE),
```

Passwords for local accounts are reset by administrators in *Admin → Users*.
