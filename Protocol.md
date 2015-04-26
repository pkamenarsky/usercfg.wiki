## Get available commands

    Request: GET $HOST/info
    Response:
    [
      [ command-name,
        { name: <string>,
          confirm: <bool>,
          auth: <bool>,
          options: [ { description: <string>,
                       name: <string>,
                       short: <string>,
                       default: <string>,
                       required: <bool>,
                       prompt: ["visible"/"invisible", <bool>]
                     }, ...
                   ]
        }
      ], ...
    ]