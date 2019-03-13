In this lesson, we will Understand the concept of Deserialization with RestSharp in C# 
### What is Deserialization?
* Deserialization Converting any encoding format ### to Objects

RestSharp includes deserializers to process XML and JSON. Upon receiving a response, RestClient chooses the correct deserializer to use based on the Content-Type returned by the server.

### The built-in content types supported are:
* application/json - JsonDeserializer
* application/xml - XmlDeserializer
* text/json - JsonDeserializer
* text/xml - XmlDeserializer
* *+json - JsonDeserializer (content types using a Structured Suffix Syntax specifying JSON)
* *+xml - XmlDeserializer (content types using a Structured Suffix Syntax specifying XML)
* @*@ - XmlDeserializer (all other content types not specified)

### Why it is needed?
* Deserialize it into an object type that makes sense for the consumer, accesses the response content and check if the returned response is correct