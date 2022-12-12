This is a guide to help ease the setup of a full development environment with

- osu!
- osu-web
- osu-server-spectator

This will allow testing all operations including multiplayer, spectating, account creation etc.

## Prerequisites

- osu! in a compiling state (https://github.com/ppy/osu#developing-osu)
- `osu-web` setup using docker (https://github.com/ppy/osu-web/blob/master/SETUP.md#2-using-docker)
  - using an old `osu-web` clone may result in running under dirty/outdated files (such as a dirty `.env`), it is recommended to use a fresh clone if you're not experienced with web setups.
- osu-server-spectator in a compiling state (https://github.com/ppy/osu-server-spectator)
- All three projects should be in the same parent directory (as `osu` / `osu-web` / `osu-server-spectator`)

## Initial setup

Make sure you have [setup a client key](https://github.com/ppy/osu-web/blob/master/SETUP.md#use-the-api-from-osu). You can use it to populate `DevelopmentEndpointConfiguration.cs` in your osu! checkout (along with the endpoint URLs):

```csharp
public DevelopmentEndpointConfiguration()
{
    WebsiteRootUrl = APIEndpointUrl = @"http://localhost:8080";
    APIClientSecret = @"<generated client secret>";
    APIClientID = "<generate client ID number>";
    // note: the osu-server-spectator does not run on the same port as the local osu!web server (8080), it runs on 80 instead.
    SpectatorEndpointUrl = $"http://localhost/spectator";
    MultiplayerEndpointUrl = $"http://localhost/multiplayer";
}
```

and also update the client ID in `osu-server-spectator` (in `ConfigureJwtBearerOptions`):

```csharp
options.TokenValidationParameters = new TokenValidationParameters
{
    IssuerSigningKey = new RsaSecurityKey(rsa),
    ValidAudience = "<generated client ID number>",
    ValidateIssuer = false,
    ValidIssuer = "https://osu.ppy.sh/" // doesn't need to be updated for now as it is not validated.
};
```
Copy the set up osu!web oauth public key across to the spectator project:

```sh
cp osu-web/storage/oauth-public.key osu-server-spectator/osu.Server.Spectator/oauth-public.key
```

To make osu! work without https, you will need to adjust a few files for the time being:

```diff
diff --git a/osu.Game/Online/API/OsuJsonWebRequest.cs b/osu.Game/Online/API/OsuJsonWebRequest.cs
index 4a45a8b261..9bb8dd9628 100644
--- a/osu.Game/Online/API/OsuJsonWebRequest.cs
+++ b/osu.Game/Online/API/OsuJsonWebRequest.cs
@@ -10,10 +10,12 @@ public class OsuJsonWebRequest<T> : JsonWebRequest<T>
         public OsuJsonWebRequest(string uri)
             : base(uri)
         {
+            AllowInsecureRequests = true;
         }

         public OsuJsonWebRequest()
         {
+            AllowInsecureRequests = true;
         }

         protected override string UserAgent => "osu!";
diff --git a/osu.Game/Online/API/OsuWebRequest.cs b/osu.Game/Online/API/OsuWebRequest.cs
index 1d27899473..f062c534ae 100644
--- a/osu.Game/Online/API/OsuWebRequest.cs
+++ b/osu.Game/Online/API/OsuWebRequest.cs
@@ -10,6 +10,7 @@ public class OsuWebRequest : WebRequest
         public OsuWebRequest(string uri)
             : base(uri)
         {
+            AllowInsecureRequests = true;
         }

         public OsuWebRequest()
diff --git a/osu.Game/Online/API/RegistrationRequest.cs b/osu.Game/Online/API/RegistrationRequest.cs
index f650e5c93b..56949dfeac 100644
--- a/osu.Game/Online/API/RegistrationRequest.cs
+++ b/osu.Game/Online/API/RegistrationRequest.cs
@@ -11,6 +11,11 @@ public class RegistrationRequest : OsuWebRequest
         internal string Email;
         internal string Password;

+        public RegistrationRequest()
+        {
+            AllowInsecureRequests = true;
+        }
+
         protected override void PrePerform()
         {
             AddParameter("user[username]", Username);
```

Additionally, in order to test score submission on debug builds, you may want to set the following environment variable in `osu-web/.env`:

```
CLIENT_CHECK_VERSION=false
```

## Running

- start `osu-web`

```sh
cd osu-web
./docker-composer up
```

- start `osu-server-spectator`

```sh
cd osu-server-spectator
dotnet run -c Release
```

- start osu! (via IDE or otherwise)
  - you can use the `--debug-client-id={number}` argument with different IDs for running as many osu! instances for testing as desired.
