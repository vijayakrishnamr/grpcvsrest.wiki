To normalize the results I have run the services from Console. 

`dotnet .\VehicleTracker.dll`

![Run > dotnet .\VehicleTracker.dll](https://github.com/vijayakrishnamr/grpcvsrest/blob/main/Wiki/gRPC-server.JPG?raw=true)
![Consumer result](https://github.com/vijayakrishnamr/grpcvsrest/blob/main/Wiki/gRPC-consumer.JPG?raw=true)

Total time taken for gRPC - 3223 milli seconds


![Run > dotnet .\VehicleTracker.dll](https://github.com/vijayakrishnamr/grpcvsrest/blob/main/Wiki/rest_server.JPG?raw=true)
![](https://github.com/vijayakrishnamr/grpcvsrest/blob/main/Wiki/rest_consumer.JPG?raw=true)

Total time taken for REST - 4473 milli seconds

This difference is not significant if you are using dotnet 5.0 if you consider the benefits of REST. 

### For dotnet 3.1 

gRPC: 3199 ms
REST: 10374 ms

I also created a [new test](https://github.com/vijayakrishnamr/grpcvsrest/tree/measureprotocolperformance) without any action at database level. 
Performance:

gRPC: 2751 ms
REST: 3603 ms
Performance gain of 851 ms is not significant enough to influence your design decisions.