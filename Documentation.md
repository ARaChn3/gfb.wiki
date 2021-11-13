# Overview
Package [`gfb`](https://github.com/ARaChn3/gfb) implements a logical-fork-bomb so it can be used and customized as needed.

The package implements the type: [`ForkBomb`](#type-forkbomb) defined in [`ForkBomb.go`](https://github.com/ARaChn3/gfb/blob/main/ForkBomb.go). The type defines several methods to control the function of the logic bomb.

**NOTE**: _This package also makes use of puffgo's [`EventListener`](https://github.com/ARaChn3/puffgo/wiki/Documentation#type-eventlistener) type. For more info, visit the [puffgo project wiki](https://github.com/ARaChn3/puffgo/wiki)._

The definition of the types in the package, and the respective functions can be found below.

# Index
[Overview](#overview)<br>
[type ForkBomb](#type-forkbomb)<br>
&emsp;[func Newbomb(listener *puffgo.EventListener) *ForkBomb](#func-newbomblistener-eventlistener-forkbomb)<br>
&emsp;[func (fb *forkBomb) Arm()](#func-fb-forkbomb-arm)<br>
&emsp;[func (fb *forkBomb) Disarm()](#func-fb-forkbomb-disarm)<br>

### type ForkBomb

```go
type ForkBomb struct {

	// Listener specifies the EventListener for the bomb.
	// If Listener is nil, the ForkBomb will go off as soon
	// as the program/binary is executed.
	//
	// To create an event-listener, use the NewListener function
	// present in the puffgo project.
	// For more details, visit the puffgo wiki.
	Listener *puffgo.EventListener
}
```

[`ForkBomb`](#type-forkbomb) is a type implementing a logical-fork-bomb.

It makes use of concurrent processes via [`puffgo.EventListener`](https://github.com/ARaChn3/puffgo/wiki/Documentation#type-eventlistener) to detect the occurrence of an event that triggers the bomb. When the bomb is triggered, the forking process of the bomb begins.



### func NewBomb(listener *EventListener) *ForkBomb

```go
func NewBomb(listener EventListener) *ForkBomb
```


[NewBomb()](#func-newbomblistener-eventlistener-forkbomb) returns a pointer of type: [*ForkBomb](#type-forkbomb). It takes in the following arguments:

- `listener` Type: [EventListener](#type-eventlistener)

Specifies the event-listener for the fork-bomb to listen for the triggering event.
If listener is `nil`, the fork-bomb will go off as soon as the binary/program is executed.
NOTE: For the fork-bomb to go off, it needs to be armed, this can be done using [`Arm`](#func-fb-forkbomb-arm)


### func (fb *ForkBomb) Arm()

```go
func (fb *ForkBomb) Arm()
```

[Arm()](#func-fb-forkbomb-arm) allows the activation of the bomb. If a bomb is not armed, it won't be triggered even if the event defined in `Listener` occurs. 


### func (fb *ForkBomb) Disarm()

```go
func (fb *ForkBomb) Disarm()
```

[Disarm()](#func-fb-forkbomb-disarm) allows the deactivation of the bomb.