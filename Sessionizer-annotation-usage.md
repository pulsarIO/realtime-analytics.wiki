# First stage

This stage will create hint for sessionizer based on the input raw events.

## @Session 

This annotation is used to provide hint for sessionizer to create/load session

    @Session("SOJMainSession")
    select si as _pk_, _ct as _timestamp_, __sessionTTL as _duration_
    from PULSAREvent(si is not null and _ct is not null);

The statement should return _pk_ as the identifier of the session. And it can also return optional _timestamp_ as the event timestamp, _duration_ as the session max inactivity time.

# Second stage

These annotations used in the main sessionizer and sub sessionizer to run sessionizer logic.

## @SubSession

This annotation is used to provide hint for sessionizer to create/load sub session, only can be used in the main sessionizer.

    @SubSession("AppSession")
    select app as _pk_
    from PULSAREvent(p is not null);
	
The statement should return _pk_ as the identifier of the sub session. And it can also return an optional _duration_ as the sub session max inactivity time.

## @UpdateState 

Save sate to session, it will use the selected field (key-value map) to store it into session variable.

    @UpdateState
    select p as page from PULSAREvent;

Store the value of p tag into session variable page. The state can be accessed via **session.string('p')** if the p type is string. **session.int('p')** if p type is int. It can select one or more fields in the select clauses.

## @AppendState

Append data into a list variable

    @AppendState(name="pageList ", colname="page", unique=”true”)
    select p as page from PULSAREvent;

Append the current page to session pageList variable.You can use **session.list('pageList')** to read the data.





