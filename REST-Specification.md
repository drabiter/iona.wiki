### Create (POST)

**status header**: 201 <br/>
**content-type**: application/json <br/>
**accept**: application/json <br/>
**method**: POST <br/>
**URL**: `/model`

By POST-ing JSON representation of the model, a new record will be inserted.

### Read (GET)

**status header**: 200 <br/>
**content-type**: application/json <br/>
**method**: GET <br/>
**URL**: `/model/{id}` or `/model`

By giving `id` as URL parameter, a JSON representing model with that `id` will be returned. If not, all records on model's table will be returned.

### Update (PUT)

**status header**: 200 <br/>
**content-type**: application/json <br/>
**accept**: application/json <br/>
**method**: PUT <br/>
**URL**: `/model/{id}`

By PUT-ing JSON representation of the model, the record with `id` will be updated and then returned as JSON.

### Delete (DELETE)

**status header**: 202 <br/>
**content-type**: text/plain <br/>
**method**: DELETE <br/>
**URL**: `/model/{id}`

By DELETE-ing, the record with `id` will be deleted.