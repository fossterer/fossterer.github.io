# Programming Series: To async or not to async - That is the question (Part-1)

1 DB call method created inside a Repository class today might be one being called inside just 1 Service class method.
That service class method might not be doing any other DB calls today. That doesn't mean it wil one day come to do so.
1 controller method today could be doing just this 1 service call and nothing else. That doesn't mean it will eventually start calling more such service methods.

A `Repository method`

taken together with

a `Service method`

taken together with

a `Controller method`

though at this day might be requested be made sync instead of letting them stay async, we can't say that with confidence if one day we might benefit by making any of them async.

Cases could be where more and more IN clauses added into the SQL query render it substantially slower or a service making too many repository calls becoming heavy.

At that point, this DB method could be used in, for example, 7 different services and those 7 different services could be called from 8 different controllers. Some of those controllers could further be using these services among other services before or after.

Turning this method then to async would mean having to touch the entire tree.

Rather, by having everything async from the outset, as is the case now, there is nothing to lose and any service and thereby controller can benefit from the async approach.

## Conclusion

Since there is no price paid by having everything async always but there could be a high price of having to touch too many consumers (services, controllers) if anything has to be made async at a later stage, I find that the status quo should be maintained