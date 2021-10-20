## How to add a rule

All the N3 rules are stored in the `n3/` folder. Create a new rule by adding a N3 document to this directory.

General rules that work for all are in the main directory. Rules that are specific for a service hub are defined
in the subdirectories (e.g. `n3/archivator`).

The `etc` directory contains for the developent `dev` and production `prod` environment configuration files that
can be used in the N3 documents:

```
cat etc/dev/alice.json
{
    "me"      : "http://localhost:2000/alice/card.ttl#me",
    "output"  : "local/orchestrator/alice" ,
    "input"   : ["n3"] 
}
```

## Upload rules to remote Solid servers

For the experiment remote Solid servers are used to store the N3 business rules. Use the `make` to upload the rules to the
demonstration server:

* `make archivator-upload`
* `make registrator-upload`

## Download rules from the remote Solid server

On a production machine these rules can be downloaded to the correct working directory using a `make` command:

* `make archivator-download`
* `make registrator-download` 

* `me` : is the WebId of alice
* `output` : is the directory where the parsed N3 rules should be stored
* `n3`: is the input directory for all Alice-s business rules

The command `make rules` will parse all the rules defined by the configuration files using the [Mustache](https://www.npmjs.com/package/mustache) template engine.

## Test the rules

Use the `bin/test_rules.sh` to check what happens when the Orchestrator run a folder of rules against a remote URL.
E.g.

```
# Run a notification against all Alice rules
bin/test_rules.sh http://the.location.of.a/notification.json. local/orchestator/alice
```