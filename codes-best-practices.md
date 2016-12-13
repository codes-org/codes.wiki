# CODES Best Practices

## CODES: modularizing models

This section covers some of the basic principles of how to organize model
components to be more modular and easier to reuse across CODES models.

### Units of time

ROSS does not dictate the units to be used in simulation timestamps.
The tw_stime type could represent any time unit
(e.g. days, hours, seconds, nanoseconds, etc.).  When building CODES
models you should **always treat timestamps as double precision floating
point numbers representing nanoseconds**, however.
All components within a model must agree on the time units in order to
advance simulation time consistently.  Several common utilities in the
CODES project expect to operate in terms of nanoseconds.

### Organizing models by LP types

ROSS allows you to use as many different LP types as you would like to
construct your models.  Try to take advantage of this as much as possible by
organizing your simulation so that each component of the system that you are
modeling is implemented within its own LP type.  For example, a storage
system model might use different LPs for hard disks, clients, network
adapters, and servers.  There are multiple reasons for dividing up models
like this:

* General modularity: makes it easier to pull out particular components (for example, a disk model) for use in other models.
* Simplicity: if each LP type is only handling a limited set of events, then the event structure, state structure, and event handler functions will all be much smaller and easier to understand.
* Reverse computation: it makes it easier to implement reverse computation, not only because the code is simpler, but also because you can implement and test reverse computation per component rather than having to apply it to an entire model all at once before testing.

It is also important to note that you can divide up models not just by
hardware components, but also by functionality, just as
you would modularize the implementation of a distributed file system.  For
example, a storage daemon might include separate LPs for replication, failure
detection, and reconstruction.  Each of those LPs can share the same network
card and disk resources for accurate modeling of resource usage.  They key
reason for splitting them up is to simplify the model and to encourage
reuse.

One hypothetical downside to splitting up models into multiple LP types is that it likely
means that your model will generate more events than a monolithic model
would have.  Remember that **ROSS is really efficient at generating and
processing events**, though!  It is usually a premature optimization to try to optimize a model by
replacing events with function calls in cases where you know the necessary
data is available on the local MPI process.  Also recall that any information
exchanged via event automatically benefits by shifting burden for
tracking/retaining event data and event ordering into ROSS rather than your
model.  This can help simplify reverse computation by breaking complex
operations into smaller, easier to understand (and reverse) event units with
deterministic ordering.

### Sharing message representation

It is often difficult to debug cases where an LP sends a message to the wrong
LP, as the event structures can be completely different. Hence, it greatly aids
debugging to adhere to a common structure in messages. In particular, the
message header struct *msg_header* in lp-msg.h should be placed and
used at the top of every LP's event structure, enabling inspection of any kind
of message in the simulation. The ``magic'' number should be unique to each LP
type to delineate what the expected type of the intended LP recipient. It is a
similarly good idea to use unique event type IDs.

### Providing a sane communication API between LPs

ROSS operates by exchanging events between LPs.  If an LP is sending
an event to another LP of the same type, then in general it can do so
by allocating an event structure (e.g. tw_event_new()),
populating the event structure, and transmitting it
(e.g. tw_event_send()).  If an LP is sending an event to
another LP of a different type, however, then it should use an
explicit API to do so without exposing the other LP's event structure
definition.  Event structures are not a robust API for exchanging data
across different LP types.  If one LP type accesses the event (or state)
structure of another LP type, then it entangles the two components such
that one LP is dependent upon the internal architecture of another LP.
This not only makes it difficult to reuse components, but also makes it
difficult to check for incompatibilities at compile time.  The compiler
has no way to know which fields in a struct must be set before sending
an event.

For these reasons we encourage that a) each LP be implemented in a separate
source file and b) all event structs and state structs
be defined only within those source files.  They should not be exposed in external
headers.  If the definitions are placed in a header then it makes it
possible for those event and state structs to be used as an ad-hoc interface
between LPs of different types.

