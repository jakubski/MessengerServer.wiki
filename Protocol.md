# Request-Response Protocol
All packets start with one byte of prefix which indicates the type of request/response and determines its interpretation. Elements in [square brackets] are deemed mandatory, elements in {curly brackets} will be included depending on the assigned flag. Elements written in lowercase are of unpredictable length, otherwise the length is known:
* _D_ (delimiter, = 0x0D) – 1 byte
* _FLAG_ – 1 byte
* _KEY_ (user's identification key) – 4 bytes
* _STATUS_ – 1 byte


## Client requests:

0 - SIGNUP
> `[0x00][email][D][login][D][password]`

1 - LOGIN
> `[0x01][login][D][password]`

3 - GETCONTACTS
> `[0x03][KEY]`

4 - ADDCONTACT
> `[0x04][KEY][D][contact]`

6 - MESSAGE
> `[0x06][KEY][D][contact][D][message]`


## Server responses:

0 - SIGNUP
> `[0x00][FLAG]`
> > `FLAG:`
* `0x00 - success`
* `0x01 - failure: e-mail address taken`
* `0x04 - failure: login taken`

1 - LOGIN
> `[0x01][FLAG]{D}{KEY}`
> > `FLAG:`
* `0x00 - success + identification key`
* `0x01 - failure: invalid login`
* `0x02 - failure: invalid password`

2 - MESSAGE
> `[0x02][contact][D][message]`

3 - GETCONTACTS
> `[0x03][FLAG]{D}{contact}{D}{STATUS}...`
> > `FLAG:`
* `0x00 - contacts found + pairs of <contact, status>`
* `0x01 - no contacts found`
> > `STATUS:`
* `0x00 - offline`
* `0x01 - online`

4 - ADDCONTACT
> `[0x04][FLAG]{D}{STATUS}`
> > `FLAG:`
* `0x00 - success + contact's status`
* `0x01 - failure: contact does not exist`
> > `STATUS:`
* `0x00 - offline`
* `0x01 - online`

5 - STATUSUPDATE
> `[0x05][contact][D][STATUS]`
> > `STATUS:`
* `0x00 - offline`
* `0x01 - online`