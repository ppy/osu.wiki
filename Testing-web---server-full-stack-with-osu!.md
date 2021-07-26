This is a guide to help ease the setup of a full development environment with

- osu!
- osu-web
- osu-server-spectator

This will allow testing all operations including multiplayer, spectating, account creation etc.

## Prerequisites

- osu! in a compiling state (https://github.com/ppy/osu#developing-osu)
- `osu-web` setup using docker (https://github.com/ppy/osu-web/blob/master/SETUP.md#2-using-docker)
- osu-server-spectator in a compiling state (https://github.com/ppy/osu-server-spectator)
- All three projects should be in the same parent directory (as `osu` / `osu-web` / `osu-server-spectator`)

Make sure you have [setup a client key](https://github.com/ppy/osu-web/blob/master/SETUP.md#use-the-api-from-osu). You can use it to populate `DevelopmentEndpointConfiguration.cs` in your osu! checkout:

```csharp
        public DevelopmentEndpointConfiguration()
        {
            WebsiteRootUrl = APIEndpointUrl = @"http://localhost:8080";
            APIClientSecret = @"<generated client secret>";
            APIClientID = "<generate client ID number>";
            SpectatorEndpointUrl = $"http://localhost/spectator";
            MultiplayerEndpointUrl = $"http://localhost/multiplayer";
        }
```

and also update the client ID in `osu-server-spectator` (in )

Copy the oauth public key across to the spectator project:

```sh
cp osu-web/storage/oauth-public.key osu-server-spectator/osu.Server.Spectator/oauth-public.key
```

## Running

- start `osu-web`

```sh
cd osu-web
./docker-composer up
```