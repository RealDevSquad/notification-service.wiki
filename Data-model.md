##  DATA MODEL

#### NOTIFICATION MODEL
```
{
    id: string,
    type: ['EMAIL', 'SMS', 'WHATSAPP', 'PUSH', 'MOBILE'],
    userId: string,
    message: string,
    createAt: timestamp,
    prority: ['HIGH', 'MEDIUM', 'LOW'],
    ownerId: string,
    sendingService: string, // Service which will call this, not sure if it's required
}
```


#### NOTIFICATION SCHEDULE 
```
{
    notificationID: string,
    sendAt: timeStamp,
}
```


#### NOTIFICATION STATUS 
```
{
    notificationID: string,
    status: ['SENT', 'PENDING', 'FAILED'],
    createdAt: timeStamp,
    error: {} //'reason if failed'
}
```


// FOR LATER
#### TEMPLATE MODEL
```
{
    id: string,
    name: string,
    message: 'HELLO ${name}, '
    params: [{
      name: 'Username',
      placeHolder: 'name'
    },],
}
```