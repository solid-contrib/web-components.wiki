Web components need to be able to make authenticated read and write operations.

Strategies include:

- PodOS components receive a session from a root app component by emitting an event
- solid-web-components use a globally defined RDF store 
- https://github.com/SolidLabResearch/lit-solid-login provides a callback function to receive an authenticated fetch