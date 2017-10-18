Here follows an in-depth description of how rules are processed. This was auto-generated from our Mocha test runner output, but should give you a very detail run-down of what to expect, and what is supported and not supported.

# TOC
   - [IngoToZimbraConverter](#ingotozimbraconverter)
     - [when initialised with a command line interface](#ingotozimbraconverter-when-initialised-with-a-command-line-interface)
     - [when the data is found in the database](#ingotozimbraconverter-when-the-data-is-found-in-the-database)
     - [when valid rules are returned](#ingotozimbraconverter-when-valid-rules-are-returned)
     - [when invalid or superfluous rules are returned](#ingotozimbraconverter-when-invalid-or-superfluous-rules-are-returned)
     - [when no rules are returned](#ingotozimbraconverter-when-no-rules-are-returned)
     - [when no Ingo preferences data is found at all](#ingotozimbraconverter-when-no-ingo-preferences-data-is-found-at-all)
<a name=""></a>
 
<a name="ingotozimbraconverter"></a>
# IngoToZimbraConverter
<a name="ingotozimbraconverter-when-initialised-with-a-command-line-interface"></a>
## when initialised with a command line interface
sets the script version.

```js
converter.initialiseApplication();
// noinspection JSUnresolvedVariable, JSAnnotator, BadExpressionStatementJS
expect(commandLineInterface.version).to.have.been.called;
```

sets the application description version.

```js
converter.initialiseApplication();
// noinspection JSUnresolvedVariable, JSAnnotator
expect(commandLineInterface.description).to.have.been.calledWith("Read Horde / Ingo rules from the preferences database and write a script which can be piped to Zimbra's zmprov command.");
```

expects the mailbox argument.

```js
converter.initialiseApplication();
// noinspection JSUnresolvedVariable, JSAnnotator
expect(commandLineInterface.arguments).to.have.been.calledWith('<mailbox>');
```

expects the database host option.

```js
converter.initialiseApplication();
// noinspection JSUnresolvedVariable, JSAnnotator
expect(commandLineInterface.option).to.have.been.calledWith('-H, --database-host <host>', 'Database host (default localhost)');
```

expects the database port option.

```js
converter.initialiseApplication();
// noinspection JSUnresolvedVariable, JSAnnotator
expect(commandLineInterface.option).to.have.been.calledWith('-P, --database-port <port>', 'Database port (default 3306)');
```

expects the database option.

```js
converter.initialiseApplication();
// noinspection JSUnresolvedVariable, JSAnnotator
expect(commandLineInterface.option).to.have.been.calledWith('-d, --database <database>', 'Database name (default horde)');
```

expects the database user option.

```js
converter.initialiseApplication();
// noinspection JSUnresolvedVariable, JSAnnotator
expect(commandLineInterface.option).to.have.been.calledWith('-u, --database-user <user>', 'Database user name');
```

expects the database password option.

```js
converter.initialiseApplication();
// noinspection JSUnresolvedVariable, JSAnnotator
expect(commandLineInterface.option).to.have.been.calledWith('-p, --database-password <password>', 'Database password');
```

expects the no-exit flag.

```js
converter.initialiseApplication();
// noinspection JSUnresolvedVariable, JSAnnotator
expect(commandLineInterface.option).to.have.been.calledWith('-n, --no-exit', 'Suppress writing of exit statements');
```

expects the debug flag.

```js
converter.initialiseApplication();
// noinspection JSUnresolvedVariable, JSAnnotator
expect(commandLineInterface.option).to.have.been.calledWith('-D, --debug', 'Write warnings when skipping invalid or unwanted rules');
```

sets a callback action for the command line interface.

```js
converter.initialiseApplication();
// noinspection JSUnresolvedVariable, JSAnnotator, BadExpressionStatementJS
expect(commandLineInterface.action).to.have.been.called;
```

parses the command line arguments.

```js
converter.initialiseApplication();
// noinspection JSUnresolvedVariable, JSAnnotator, BadExpressionStatementJS
expect(commandLineInterface.parse).to.have.been.calledWith(process.argv);
```

queries the database for the Ingo preferences for the given mailbox using its local part as ID.

```js
const query = 'SELECT pref_uid AS mailbox_id, pref_value as rules ' +
    'FROM horde_prefs ' +
    'WHERE pref_uid = ? ' +
    'AND pref_scope = ? ' +
    'AND pref_name = ?';
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(databaseInstance.exec).to.have.been.calledWith(query, ['foo', 'ingo', 'rules']);
```

<a name="ingotozimbraconverter-when-the-data-is-found-in-the-database"></a>
## when the data is found in the database
normalizes Unicode characters in the rule string for compatiblity.

```js
const rules = {
    normalize: sandbox.stub().returnsThis(),
    replace: sandbox.stub().returnsThis()
};
databaseInstance.exec = sandbox.stub().returnsPromise().resolves([{rules: rules}]);
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(rules.normalize).to.have.been.calledWith('NFC');
```

fixes the incorrect string lengths in the rule string after normalizing it.

```js
const normalizedString = {
    replace: sandbox.stub().returnsThis()
};
const rules = {
    normalize: sandbox.stub().returns(normalizedString),
};
databaseInstance.exec = sandbox.stub().returnsPromise().resolves([{rules: rules}]);
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(normalizedString.replace).to.have.been.calledWith(/s:(\d+):"(.*?)";/gu, sinon.match.any);
```

uses the PHP serializer polyfill to unserialize the rules.

```js
const rules = '{s:10:"Some Rules"}';
phpSerializer.unserialize = sandbox.stub().returns(returnedRules);
databaseInstance.exec = sandbox.stub().returnsPromise().resolves([{rules: rules}]);
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(phpSerializer.unserialize).to.have.been.calledWith(rules);
```

correctly calculates the lengths of unicode strings when passing them to the polyfill.

```js
databaseInstance.exec = sandbox.stub().returnsPromise().resolves([{rules: 's:33:"String with multibyte character é";'}]);
phpSerializer.unserialize = sandbox.stub().returns(returnedRules);
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(phpSerializer.unserialize).to.have.been.calledWith('s:34:"String with multibyte character é";');
```

<a name="ingotozimbraconverter-when-valid-rules-are-returned"></a>
## when valid rules are returned
writes out a command to set the mailbox.

```js
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('sm foo@bar.com \n');
```

includes two exit statements to make sure that zmprov exits automatically.

```js
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('exit\nexit\n');
```

omits the exist statements if the no-exit flag was specified.

```js
commandLineInterface.exit = false;
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.not.have.been.calledWith('exit\nexit\n');
```

makes sure that all rule names for the mailbox are unique.

```js
returnedRules = [
    {
        action: '1',
        'action-value': null,
        combine: '1',
        conditions: [
            {
                field: 'From',
                match: 'is',
                value: 'bar@baz.com'
            }
        ],
        name: 'Duplicate Rule Name',
        stop: null
    },
    {
        action: '1',
        'action-value': null,
        combine: '1',
        conditions: [
            {
                field: 'From',
                match: 'is',
                value: 'baz@baz.com'
            }
        ],
        name: 'Duplicate Rule Name',
        stop: null
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "Duplicate Rule Name 2" active all address "From" all is "baz@baz.com"  keep  \n');
```

properly escapes backslashes if they are the last character in the rule name string.

```js
returnedRules = [
    {
        action: '1',
        'action-value': null,
        combine: '1',
        conditions: [
            {
                field: 'From',
                match: 'is',
                value: 'bar@baz.com'
            }
        ],
        name: 'Bullshit rule name \\',
        stop: null
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "Bullshit rule name \\\\" active all address "From" all is "bar@baz.com"  keep  \n');
```

properly escapes double quotes if they appear in condition values.

```js
returnedRules = [
    {
        action: '1',
        'action-value': null,
        combine: '1',
        conditions: [
            {
                field: 'From',
                match: 'is',
                value: '"bar@baz.com"'
            }
        ],
        name: 'Rule with bullshit value',
        stop: null
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "Rule with bullshit value" active all address "From" all is "\\"bar@baz.com\\""  keep  \n');
```

does not blindly double escape double quotes if they are already escaped.

```js
returnedRules = [
    {
        action: '1',
        'action-value': null,
        combine: '1',
        conditions: [
            {
                field: 'From',
                match: 'is',
                value: '\\"bar@baz.com\\"'
            }
        ],
        name: 'Rule with bullshit value',
        stop: null
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "Rule with bullshit value" active all address "From" all is "\\"bar@baz.com\\""  keep  \n');
```

translates action 1 to a keep rule.

```js
returnedRules = [
    {
        action: '1',
        'action-value': null,
        combine: '1',
        conditions: [
            {
                field: 'From',
                match: 'is',
                value: 'bar@baz.com'
            }
        ],
        name: 'The Rule',
        stop: null
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "The Rule" active all address "From" all is "bar@baz.com"  keep  \n');
```

translates action 1 with stop to a keep rule with stop.

```js
returnedRules = [
    {
        action: '1',
        'action-value': null,
        combine: '2',
        conditions: [
            {
                field: 'From',
                match: 'contains',
                value: 'baz@baz.com'
            }
        ],
        name: 'Another Rule',
        stop: '1'
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "Another Rule" active any address "From" all contains "baz@baz.com"  keep  stop\n');
```

translates action 2 to a fileinto rule.

```js
returnedRules = [
    {
        action: '2',
        'action-value': 'Some/Folder',
        combine: '2',
        conditions: [
            {
                field: 'From',
                match: 'contains',
                value: 'baz@baz.com'
            },
            {
                field: 'Subject',
                match: 'contains',
                value: 'SOMETHING'
            }
        ],
        name: 'A Rule',
        stop: null
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "A Rule" active any address "From" all contains "baz@baz.com" header "subject"  contains "SOMETHING"  fileinto "Some/Folder" \n');
```

translates action 3 to a discard rule.

```js
returnedRules = [
    {
        action: '3',
        'action-value': null,
        combine: '2',
        conditions: [
            {
                field: 'From',
                match: 'contains',
                value: 'baz@baz.com'
            },
            {
                field: 'Subject',
                match: 'contains',
                value: 'SOMETHING'
            }
        ],
        name: 'A Rule',
        stop: '1'
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "A Rule" active any address "From" all contains "baz@baz.com" header "subject"  contains "SOMETHING"  discard  stop\n');
```

translates action 4 to a discard rule.

```js
returnedRules = [
    {
        action: '4',
        'action-value': 'foo@foo.com',
        combine: '1',
        conditions: [
            {
                field: 'Subject',
                match: 'contains',
                value: 'SOMETHING'
            }
        ],
        name: 'A Rule',
        stop: '1'
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "A Rule" active all header "subject"  contains "SOMETHING"  redirect "foo@foo.com" stop\n');
```

translates action 5 to a keep redirect rule.

```js
returnedRules = [
    {
        action: '5',
        'action-value': 'foo@foo.com',
        combine: '1',
        conditions: [
            {
                field: 'Subject',
                match: 'contains',
                value: 'SOMETHING'
            }
        ],
        name: 'A Rule',
        stop: '1'
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "A Rule" active all header "subject"  contains "SOMETHING"  keep redirect "foo@foo.com" stop\n');
```

translates action 6 to a discard rule.

```js
returnedRules = [
    {
        action: '6',
        'action-value': 'foo@foo.com',
        combine: '1',
        conditions: [
            {
                field: 'Subject',
                match: 'contains',
                value: 'SOMETHING'
            }
        ],
        name: 'A Rule',
        stop: '1'
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "A Rule" active all header "subject"  contains "SOMETHING"  discard  stop\n');
```

translates action 11 to a keep fileinto rule.

```js
returnedRules = [
    {
        action: '11',
        'action-value': 'Another/Folder',
        combine: '1',
        conditions: [
            {
                field: 'Subject',
                match: 'contains',
                value: 'SOMETHING'
            }
        ],
        name: 'A Rule',
        stop: '1'
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "A Rule" active all header "subject"  contains "SOMETHING"  keep fileinto "Another/Folder" stop\n');
```

translates action 13 to a notify rule.

```js
returnedRules = [
    {
        action: '13',
        'action-value': 'foo@bar.com',
        combine: '1',
        conditions: [
            {
                field: 'Subject',
                match: 'contains',
                value: 'SOMETHING'
            }
        ],
        name: 'A Notify Rule',
        stop: '1'
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "A Notify Rule" active all header "subject"  contains "SOMETHING"  notify "foo@bar.com" "Delivery notification" "A message has been delivered to your account which matched notification rule \\"A Notify Rule\\"" stop\n');
```

ignores incomplete conditions.

```js
returnedRules = [
    {
        action: '1',
        'action-value': null,
        combine: '2',
        conditions: [
            {
                field: 'From',
                match: 'contains',
                value: ''
            },
            {
                field: 'From',
                match: 'is',
                value: 'bar@baz.com'
            }
        ],
        name: 'The Rule',
        stop: null
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "The Rule" active any address "From" all is "bar@baz.com"  keep  \n');
```

ignores conditions with no field.

```js
returnedRules = [
    {
        action: '1',
        'action-value': null,
        combine: '2',
        conditions: [
            {
                field: '',
                match: 'contains',
                value: 'Something'
            },
            {
                field: 'From',
                match: 'is',
                value: 'bar@baz-nofield.com'
            }
        ],
        name: 'Condition with no field Rule',
        stop: null
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "Condition with no field Rule" active any address "From" all is "bar@baz-nofield.com"  keep  \n');
```

ignores unsupported "regex" conditions.

```js
returnedRules = [
    {
        action: '1',
        'action-value': null,
        combine: '2',
        conditions: [
            {
                field: 'From',
                match: 'regex',
                value: 'foo@foo.com'
            },
            {
                field: 'From',
                match: 'is',
                value: 'bar@bar-regex.com'
            }
        ],
        name: 'The Rule',
        stop: null
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "The Rule" active any address "From" all is "bar@bar-regex.com"  keep  \n');
```

ignores unsupported "less" conditions.

```js
returnedRules = [
    {
        action: '1',
        'action-value': null,
        combine: '2',
        conditions: [
            {
                field: 'From',
                match: 'less',
                value: 'foo@foo.com'
            },
            {
                field: 'From',
                match: 'is',
                value: 'bar@bar-less.com'
            }
        ],
        name: 'The Rule',
        stop: null
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "The Rule" active any address "From" all is "bar@bar-less.com"  keep  \n');
```

ignores unsupported "greater" conditions.

```js
returnedRules = [
    {
        action: '1',
        'action-value': null,
        combine: '2',
        conditions: [
            {
                field: 'From',
                match: 'greater',
                value: 'foo@foo.com'
            },
            {
                field: 'From',
                match: 'is',
                value: 'bar@bar-greater.com'
            }
        ],
        name: 'The Rule',
        stop: null
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "The Rule" active any address "From" all is "bar@bar-greater.com"  keep  \n');
```

ignores unsupported "less than or equal to" conditions.

```js
returnedRules = [
    {
        action: '1',
        'action-value': null,
        combine: '2',
        conditions: [
            {
                field: 'From',
                match: 'less than or equal to',
                value: 'foo@foo.com'
            },
            {
                field: 'From',
                match: 'is',
                value: 'bar@bar-less-equal.com'
            }
        ],
        name: 'The Rule',
        stop: null
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "The Rule" active any address "From" all is "bar@bar-less-equal.com"  keep  \n');
```

ignores unsupported "greater than or equal to" conditions.

```js
returnedRules = [
    {
        action: '1',
        'action-value': null,
        combine: '2',
        conditions: [
            {
                field: 'From',
                match: 'greater than or equal to',
                value: 'foo@foo.com'
            },
            {
                field: 'From',
                match: 'is',
                value: 'bar@bar-greater-equal.com'
            }
        ],
        name: 'The Rule',
        stop: null
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "The Rule" active any address "From" all is "bar@bar-greater-equal.com"  keep  \n');
```

ignores unsupported "over" conditions.

```js
returnedRules = [
    {
        action: '1',
        'action-value': null,
        combine: '2',
        conditions: [
            {
                field: 'From',
                match: 'over',
                value: 'foo@foo.com'
            },
            {
                field: 'From',
                match: 'is',
                value: 'bar@bar-over.com'
            }
        ],
        name: 'The Rule',
        stop: null
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "The Rule" active any address "From" all is "bar@bar-over.com"  keep  \n');
```

ignores unsupported "under" conditions.

```js
returnedRules = [
    {
        action: '1',
        'action-value': null,
        combine: '2',
        conditions: [
            {
                field: 'From',
                match: 'under',
                value: 'foo@foo.com'
            },
            {
                field: 'From',
                match: 'is',
                value: 'bar@bar-under.com'
            }
        ],
        name: 'The Rule',
        stop: null
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "The Rule" active any address "From" all is "bar@bar-under.com"  keep  \n');
```

ignores unsupported "greater than" conditions on fields other than size.

```js
returnedRules = [
    {
        action: '1',
        'action-value': null,
        combine: '2',
        conditions: [
            {
                field: 'From',
                match: 'greater than',
                value: 'foo@foo.com'
            },
            {
                field: 'From',
                match: 'is',
                value: 'bar@bar-greater-than-not-size.com'
            }
        ],
        name: 'The Rule',
        stop: null
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "The Rule" active any address "From" all is "bar@bar-greater-than-not-size.com"  keep  \n');
```

ignores size conditions with no match value.

```js
returnedRules = [
    {
        action: '1',
        'action-value': null,
        combine: '2',
        conditions: [
            {
                field: 'Size',
                match: 'greater than',
                value: ''
            },
            {
                field: 'From',
                match: 'is',
                value: 'bar@bar-invalid-size.com'
            }
        ],
        name: 'The Rule',
        stop: null
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "The Rule" active any address "From" all is "bar@bar-invalid-size.com"  keep  \n');
```

remaps "begins with" matches to "contains".

```js
returnedRules = [
    {
        action: '3',
        'action-value': null,
        combine: '1',
        conditions: [
            {
                field: 'Subject',
                match: 'begins with',
                value: 'SOMETHING'
            }
        ],
        name: 'A Rule',
        stop: null
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "A Rule" active all header "subject"  contains "SOMETHING"  discard  \n');
```

remaps "ends with" matches to "contains".

```js
returnedRules = [
    {
        action: '3',
        'action-value': null,
        combine: '1',
        conditions: [
            {
                field: 'Subject',
                match: 'ends with',
                value: 'SOMETHING'
            }
        ],
        name: 'A Rule',
        stop: null
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "A Rule" active all header "subject"  contains "SOMETHING"  discard  \n');
```

remaps "not begins with" matches to "not_contains".

```js
returnedRules = [
    {
        action: '3',
        'action-value': null,
        combine: '1',
        conditions: [
            {
                field: 'Subject',
                match: 'not begins with',
                value: 'SOMETHING'
            }
        ],
        name: 'A Rule',
        stop: null
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "A Rule" active all header "subject"  not_contains "SOMETHING"  discard  \n');
```

remaps "not ends with" matches to "not_contains".

```js
returnedRules = [
    {
        action: '3',
        'action-value': null,
        combine: '1',
        conditions: [
            {
                field: 'Subject',
                match: 'not ends with',
                value: 'SOMETHING'
            }
        ],
        name: 'A Rule',
        stop: null
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "A Rule" active all header "subject"  not_contains "SOMETHING"  discard  \n');
```

remaps "equal" matches to "is".

```js
returnedRules = [
    {
        action: '3',
        'action-value': null,
        combine: '1',
        conditions: [
            {
                field: 'Subject',
                match: 'ends with',
                value: 'SOMETHING'
            }
        ],
        name: 'A Rule',
        stop: null
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "A Rule" active all header "subject"  contains "SOMETHING"  discard  \n');
```

remaps "not contain" matches to "not_contains".

```js
returnedRules = [
    {
        action: '3',
        'action-value': null,
        combine: '1',
        conditions: [
            {
                field: 'Subject',
                match: 'not contain',
                value: 'SOMETHING'
            }
        ],
        name: 'A Rule',
        stop: null
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "A Rule" active all header "subject"  not_contains "SOMETHING"  discard  \n');
```

remaps "not exist" matches to "not_contains".

```js
returnedRules = [
    {
        action: '3',
        'action-value': null,
        combine: '1',
        conditions: [
            {
                field: 'Subject',
                match: 'not exist',
                value: 'SOMETHING'
            }
        ],
        name: 'A Not Exist Rule',
        stop: null
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "A Not Exist Rule" active all header "subject"  not_contains "SOMETHING"  discard  \n');
```

remaps "exists" matches with action value to "contains".

```js
returnedRules = [
    {
        action: '3',
        'action-value': null,
        combine: '1',
        conditions: [
            {
                field: 'Subject',
                match: 'exists',
                value: 'SOMETHING'
            }
        ],
        name: 'An Exists Rule',
        stop: null
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "An Exists Rule" active all header "subject"  contains "SOMETHING"  discard  \n');
```

translates size rules with greater than matchers into the correct Zimbra format.

```js
returnedRules = [
    {
        action: '3',
        'action-value': null,
        combine: '1',
        conditions: [
            {
                field: 'size',
                match: 'greater than',
                value: '500KB'
            }
        ],
        name: 'A Size Greater Than Rule',
        stop: null
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "A Size Greater Than Rule" active all size over "500K"  discard  \n');
```

translates size rules with less than matchers into the correct Zimbra format.

```js
returnedRules = [
    {
        action: '3',
        'action-value': null,
        combine: '1',
        conditions: [
            {
                field: 'size',
                match: 'less than',
                value: '2MB'
            }
        ],
        name: 'A Size Less Than Rule',
        stop: null
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "A Size Less Than Rule" active all size under "2M"  discard  \n');
```

translates size rules with lowercase modifyers into the correct Zimbra format.

```js
returnedRules = [
    {
        action: '3',
        'action-value': null,
        combine: '1',
        conditions: [
            {
                field: 'size',
                match: 'less than',
                value: '2mb'
            }
        ],
        name: 'A Lowercase Size Rule',
        stop: null
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "A Lowercase Size Rule" active all size under "2M"  discard  \n');
```

translates size rules with spaces into the correct Zimbra format.

```js
returnedRules = [
    {
        action: '3',
        'action-value': null,
        combine: '1',
        conditions: [
            {
                field: 'size',
                match: 'less than',
                value: '2 kb'
            }
        ],
        name: 'A Spaced Size Rule',
        stop: null
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "A Spaced Size Rule" active all size under "2K"  discard  \n');
```

translates size rules with known malformed sizes into the correct Zimbra format.

```js
returnedRules = [
    {
        action: '3',
        'action-value': null,
        combine: '1',
        conditions: [
            {
                field: 'size',
                match: 'greater than',
                value: '1mg'
            }
        ],
        name: 'A Malformed Size Rule',
        stop: null
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "A Malformed Size Rule" active all size over "1M"  discard  \n');
```

rounds up fractional size rules to the nearest full denominator.

```js
returnedRules = [
    {
        action: '3',
        'action-value': null,
        combine: '1',
        conditions: [
            {
                field: 'size',
                match: 'less than',
                value: '0.01'
            }
        ],
        name: 'A Spaced Size Rule',
        stop: null
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('afrl "A Spaced Size Rule" active all size under "1"  discard  \n');
```

<a name="ingotozimbraconverter-when-invalid-or-superfluous-rules-are-returned"></a>
## when invalid or superfluous rules are returned
skips the Ingo Whitelist rule.

```js
returnedRules = [
    {
        action: '9',
        name: 'Whitelist'
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(console.warn).to.have.been.calledWith('# Skipping Ingo default rule "Whitelist"');
```

skips the Ingo Vacation rule.

```js
returnedRules = [
    {
        action: '8',
        disable: true,
        name: 'Vacation'
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(console.warn).to.have.been.calledWith('# Skipping Ingo default rule "Vacation"');
```

skips the Ingo Blacklist rule.

```js
returnedRules = [
    {
        action: '7',
        name: 'Blacklist'
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(console.warn).to.have.been.calledWith('# Skipping Ingo default rule "Blacklist"');
```

skips the Ingo Forward rule.

```js
returnedRules = [
    {
        action: '10',
        name: 'Forward'
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(console.warn).to.have.been.calledWith('# Skipping Ingo default rule "Forward"');
```

skips the redundant spam rule.

```js
returnedRules = [
    {
        action: '2',
        'action-value': 'INBOX.spam',
        combine: '1',
        conditions: [
            {
                field: 'X-Spam-Flag',
                match: 'contains',
                value: 'YES'
            }
        ],
        name: 'spam'
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(console.warn).to.have.been.calledWith('# Skipping redundant spam rule "spam"');
```

skips the redundant SMS notification rule.

```js
returnedRules = [
    {
        action: '14',
        'action-value': '',
        combine: '1',
        conditions: [
            {
                field: 'X-Spam-Flag',
                match: 'not exists',
                value: ''
            }
        ],
        name: 'sms-notify'
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(console.warn).to.have.been.calledWith('# Skipping SMS notification rule "sms-notify"');
```

skips rules with no conditions.

```js
returnedRules = [
    {
        action: '3',
        'action-value': '',
        combine: '1',
        conditions: [
        ],
        name: 'Some Rule'
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(console.warn).to.have.been.calledWith('# Skipping rule "Some Rule" because it has no valid conditions');
```

skips rules with action 2 which have no action value.

```js
returnedRules = [
    {
        action: '2',
        'action-value': '',
        combine: '1',
        conditions: [
            {
                field: 'subject',
                match: 'contains',
                value: 'Something'
            }
        ],
        name: 'Some Copy To Path Rule'
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(console.warn).to.have.been.calledWith('# Skipping rule "Some Copy To Path Rule" because it requires an action value but provided none');
```

skips rules with action 4 which have no action value.

```js
returnedRules = [
    {
        action: '4',
        'action-value': '',
        combine: '1',
        conditions: [
            {
                field: 'subject',
                match: 'contains',
                value: 'Something'
            }
        ],
        name: 'Some Redirect Rule'
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(console.warn).to.have.been.calledWith('# Skipping rule "Some Redirect Rule" because it requires an action value but provided none');
```

skips rules with action 11 which have no action value.

```js
returnedRules = [
    {
        action: '11',
        'action-value': '',
        combine: '1',
        conditions: [
            {
                field: 'subject',
                match: 'contains',
                value: 'Something'
            }
        ],
        name: 'Some Keep And File Rule'
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(console.warn).to.have.been.calledWith('# Skipping rule "Some Keep And File Rule" because it requires an action value but provided none');
```

skips flag rules as those are claimed to be supported by Zimbra documentation, but rejected in practice.

```js
returnedRules = [
    {
        action: '12',
        'action-value': 'SomeFlag',
        combine: '1',
        conditions: [
            {
                field: 'Subject',
                match: 'contains',
                value: 'SOMETHING'
            }
        ],
        name: 'A Flag Rule',
        stop: '1'
    }
];
phpSerializer.unserialize = () => {
    return returnedRules;
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(console.warn).to.have.been.calledWith('# Skipping flag rule "A Flag Rule" because Zimbra rejects flag rules, even though they are claimed to be valid in the documentation');
```

<a name="ingotozimbraconverter-when-no-rules-are-returned"></a>
## when no rules are returned
logs the problem and skips the mailbox entirely.

```js
phpSerializer.unserialize = () => {
    return [];
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(console.warn).to.have.been.calledWith('# No rules found for foo@bar.com');
```

writes an exit statement so that the script would still terminate properly.

```js
phpSerializer.unserialize = () => {
    return [];
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.have.been.calledWith('exit\n');
```

omits the exit statement if the no-exit flag was specified.

```js
commandLineInterface.exit = false;
phpSerializer.unserialize = () => {
    return [];
};
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.not.have.been.calledWith('exit\n');
```

<a name="ingotozimbraconverter-when-no-ingo-preferences-data-is-found-at-all"></a>
## when no Ingo preferences data is found at all
logs the problem and skips the mailbox entirely.

```js
databaseInstance.exec = sandbox.stub().returnsPromise().resolves([]);
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(console.warn).to.have.been.calledWith('# No Ingo preferences found for foo@bar.com');
```

omits the exit statement if the no-exit flag was specified.

```js
commandLineInterface.exit = false;
databaseInstance.exec = sandbox.stub().returnsPromise().resolves([]);
converter.initialiseApplication();
// noinspection JSUnresolvedVariable
expect(process.stdout.write).to.not.have.been.calledWith('exit\n');
```
