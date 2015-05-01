## Error handling

All requests return the following general response

    { status  : 'ok'
    , response: <value>
    }

If an error occurs, the response looks like this

    { status: 'error'
    , error : { code  :      <string>
              , reason: maybe<string>
              }
    }

## List of offered server commands

    Request:  GET host/info
    Response: { commands: [ <name>
                          , { name       :      <string>
                            , description:      <string>
                            , auth       : maybe<bool>
                            , confirm    : maybe<bool>
                            , options    : [ { name       :      <string>
                                             , description:      <string>
                                             , short      :      <string>
                                             , required   : maybe<bool>
                                             , prompt     : maybe[ <prompt>, <bool> ]
                                             }
                                             , ...
                                           ]
                            }
                          , ...
                          ]
              }

Whenever a command needs to be entered in an interactive fashion (think `Enter passord:`), the `<prompt>` parameter needs to be set.  `<prompt>` may either be `'prompt'` or `'invisible'`. The bool parameter indicates whether the prompt needs to be repeated.

## Commands

For commands which do not need authentication (i.e. without the `auth` parameter) just send a request to

    Request: POST host/command
      Body:  { command: <name>
             , options: [ [ <name>,   <value> ]
                        , [ <name>,   <value> ]
                        ]
             }
    Response: general response

For authenticated commands, the two supported authentication models are pubkey and password.

### Pubkey auth

The general algorithm goes likes this:

 * Compute command string
 * Request salt for a particular command
 * Sign command + salt with private key
 * Send command plus signature to server

#### Compute command string

Every command consists of a command name and a number of [option name, value] pairs. Sort the options by name and prepend with command name, i.e the command string for

    create-user, [['name', 'phil'], ['email', 'ph@example.com']]

would be

    create-useremailph@example.comnamephil

#### Request salt for a particular command

Compute the SHA1 hash of the command string. Then send a request to

    POST host/dh
      Body:     { hash    : hash }
    Response: { response: blob }

The blob is the base64 encoded salt.

#### Sign command + salt with private key

base64 decode the salt and prepend it to the command string. Then sign with private key the way ssh-agent does (or use ssh-agent), i.e. compute SHA1 hash of data and sign that. Then base64 encode the signature.


#### Send command plus signature to server

Compute SHA1 hash of public key. Send a request to

    POST host/command
      Body:     { command: <name>
                , options: [ [ <name>, <value> ]
                           , [ <name>, <value> ]
                             ]
                , sig    : [ sha1-hash-of-key, base64-encoded-signature ]
                }
    Response: general response

### Password auth

The password is just a regular option. Send a request to

    POST host/command
      Body:     { command: <name>
                , options: [ [ password, <value> ]
                           , [ <name>  , <value> ]
                           , [ <name>  , <value> ]
                           ]
                }
    Response: general response
