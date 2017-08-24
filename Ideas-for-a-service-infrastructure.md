# Some ideas ...

We are looking to build a service infrastructure to run sets of calculations on. Several features are required to create a useful way of executing calculations:

* Calculations can be called individually (**S**)
* Calculations can be called in a combined "scenario" or group (**S**)
* Different versions of a calculation (group) should be available (**I**)
* Executed calculations should be traceable by default, trace available on request (**S**)
* With potential long-running calculations, we'd like the whole system to be asynchronous by default (**I/S**)

The **S** and **I** indicators behind the features are the suggested way of providing this feature, where:

* **S** stands for **Service**, i.e. it will be realised within the RESTful service providing access
* **I** stands for **Infrastructure**, i.e. it will be realised within the proposed infrastructure

_Open points:_

* Domain objects, should we require `Format`-implicits for each?

## Accessing Calculations 

On the interface level, a calculation needs to have a technical name to access it. Right now we are using the FQN to identify and access a calculation. This is sufficient, but maybe a bit verbose. Maybe we could also allow the use of the `simpleName` iff it yields a unique result.

Example URIs:

`http://examples.scala-rules.org/service/calculations/ExampleDerivation`
`http://examples.scala-rules.org/service/calculations/main/scala/org/scalarules/example/ExampleDerivation`
`http://examples.scala-rules.org/service/calculations/main.scala.org.scalarules.example.ExampleDerivation`

## Accessing Groups

A new concept would need to created to support these "groups". They would literally group calculations together. Using FQNs feels consistent and may allow something like this:

```scala
object ExampleGroup extends CalculationGroup(
  ExampleDerivation
)
```

(Or maybe we could build another cool macro ^_^)

Example URIs:

`http://examples.scala-rules.org/service/groups/ExampleGroup`
`http://examples.scala-rules.org/service/groups/main/scala/org/scalarules/example/groups/ExampleGroup`
`http://examples.scala-rules.org/service/groups/main.scala.org.scalarules.example.groups.ExampleGroup`

## Accessing Versions

(Concurrent) Versions are notoriously hard to handle in a service. With current possibilities offered by microservice infrastructures, this becomes a whole lot easier. All that is required is a message dispatcher able to differentiate between the versions. It sounds complicated, but it could probably even be implemented using a simple nginx server:

```
             +--------------------+                        +-----------+
             |                    |        ---->           | V1.00 API |
             |                    |                        +-----------+
   ---->     |     Dispatcher     |
             |                    |                        +-----------+
             |                    |        ---->           | V1.12 API |
             +--------------------+                        +-----------+

```

## Chatting with the service

Submitting a job to the dispatcher to calculation service:

```
POST service/1.44/groups/ExampleGroup/

201 CREATED -> { ticket: 1234567, status: "queued" }
```

Fetching the status of a submitted job:

```
GET service/1.44/groups/ExampleGroup/1234567

204 NO CONTENT
 - or -
200 OK -> { ticket: 1234567, status: "queued" }
```

Fetching the result of a completed request:

```
GET service/1.44/groups/ExampleGroup/1234567

200 OK -> { ticket: 1234567, status: "completed", output: { bla: 1200 } }
```

Fetching the trace of a completed request:

```
GET service/1.44/groups/ExampleGroup/1234567/trace

200 OK -> { ticket: 1234567, input: {...}, output: {...}, trace: [...] }
```