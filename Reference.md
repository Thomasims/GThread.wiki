# Reference

This page describes all the functions and values exported by the binary module and the `threading.lua` module.
- Globals:
	- [`threading` (main context)](#user-content-g-th)
		- [`.newThread()`](#user-content-g-th-newt)
		- [`.newChannel()`](#user-content-g-th-newc)
		- [`.newPacket()`](#user-content-g-th-newp)
		- [`.getDetached()`](#user-content-g-th-getd)
		- [`.CONTEXTTYPE_*`](#user-content-g-th-ctyp)
		- [`.HEAD_*`](#user-content-g-th-head)
		- [`.LOC_*`](#user-content-g-th-loca)
		- [`.Version`](#user-content-g-th-vers)
	- [`engine` (gthread context)](#user-content-g-en)
		- [`:Block()`](#user-content-g-en-bloc)
		- [`:OpenChannel()`](#user-content-g-en-open)
		- [`:CreateTimer()`](#user-content-g-en-time)
		- [`:Sleep()`](#user-content-g-en-wait)
		- [`.newChannel()`](#user-content-g-en-newc)
		- [`.newPacket()`](#user-content-g-en-newp)
		- [`.HEAD_*`](#user-content-g-en-head)
		- [`.LOC_*`](#user-content-g-en-loca)
- Metatables:
	- [`GThread`](#user-content-m-th)
		- [...]()
	- [`GThreadChannel`](#user-content-m-ch)
		- [...]()
	- [`GThreadPacket`](#user-content-m-pk)
		- [...]()
	- [Data functions](#user-content-data)
		- [...]()

---

## <a name="g-th"/>Global `threading` (main context)

The functions and values in this table are all also available when using the `gthread` table but you will not be able to use all the functions provided by the `threading` module if you use it.

### <a name="g-th-newt"/>threading.newThread( [ type ] )
Creates a new thread.
```
Parameters:
	- type: threading.CONTEXTYPE_* (unused)
Returns:
	- [GThread object]
```

### <a name="g-th-newc"/>threading.newChannel()
Creates a new single channel.
```
Parameters: /
Returns:
	- [GThreadChannel object]
```

### <a name="g-th-newp"/>threading.newPacket( [tag] )
Creates a new packet. Optionally assign it a tag for filtering.
```
Parameters:
	- tag: number
Returns:
	- [GThreadPacket object]
```

### <a name="g-th-getd"/>threading.getDetached()
Returns all GThread objects that were garbage-collected.
```
Parameters: /
Returns:
	- table ( [GThread object] )
```

### <a name="g-th-ctyp"/>threading.CONTEXTYPE\_\*
```
CONTEXTYPE_ISOLATED
```

### <a name="g-th-head"/>threading.HEAD\_\*
Head enum for `GThreadPacket:Seek()`
```
HEAD_W
HEAD_R
```

### <a name="g-th-loca"/>threading.LOC\_\*
Location enum for `GThreadPacket:Seek()`
```
LOC_START
LOC_CUR
LOC_END
```

### <a name="g-th-vers"/>threading.Version
Version of the `gthread` module

---

## <a name="g-en"/>Global `engine` (gthread context)

The global object `engine` represents the thread itself and is only available inside GThread contexts.

### <a name="g-en-bloc"/>engine:Block( [ handles... ] )
Blocks the thread execution until one of the passed handles is ready.
Returns which handle was marked as ready along with its results.
```
Parameters:
	- handles: varargs... ( number )
Returns:
	- handle: number
	- ...
Timing:
	- Blocks until a handle in `handles` is ready
```

### <a name="g-en-open"/>engine:OpenChannel( name )
Equivalent of [`GThread:OpenChannel()`](#user-content-m-th-open) with the return values flipped.

### <a name="g-en-time"/>engine:CreateTimer( ms )
Creates a timer handle that will resolve in the given amount of milliseconds.
```
Parameters:
	- ms: number
Returns:
	- handle: number
```

### <a name="g-en-wait"/>engine:Sleep( ms ) \*
*\*Added by threading.lua*

Creates a timer and blocks on it. if ran in a coroutine it will yield the coroutine instead. (passing the created handle)
```
Parameters:
	- ms: number
Returns:
	- handle: number
Timing:
	- Blocks for `ms` milliseconds
```

### <a name="g-en-newc"/>engine.newChannel()
Equivalent of [`threading.newChannel()`](#user-content-g-th-newc)

### <a name="g-en-newp"/>engine.newPacket( [tag] )
Equivalent of [`threading.newPacket()`](#user-content-g-th-newp)

### <a name="g-en-head"/>engine.HEAD\_\*
Equivalent of [`threading.HEAD\_\*`](#user-content-g-th-head)

### <a name="g-en-loca"/>engine.LOC\_\*
Equivalent of [`threading.LOC\_\*`](#user-content-g-th-loca)

---

## <a name="m-th"/>Metatable `GThread`

These are the functions available on objects returned by [`threading.newThread()`](#user-content-g-th-newt).

### <a name="m-th-runc"/>GThread:Run()
### <a name="m-th-open"/>GThread:OpenChannel()
### <a name="m-th-attc"/>GThread:AttachChannel()
### <a name="m-th-kill"/>GThread:Kill()
### <a name="m-th-term"/>GThread:Terminate()

---

## <a name="m-ch"/>Metatable `GThreadChannel`

These are the functions available on objects returned by [`threading.newChannel()`](#user-content-g-th-newc).
The [Data functions](#user-content-data) are also available.

### <a name="m-ch-strt"/>GThreadChannel:StartPacket()
### <a name="m-ch-push"/>GThreadChannel:PushPacket()
### <a name="m-ch-geth"/>GThreadChannel:GetHandle()
### <a name="m-ch-recv"/>GThreadChannel:Receive() \*
### <a name="m-ch-wait"/>GThreadChannel:Wait() \*
### <a name="m-ch-geti"/>GThreadChannel:GetInPacket()
### <a name="m-ch-geto"/>GThreadChannel:GetOutPacket()
### <a name="m-ch-setf"/>GThreadChannel:SetFilter()
### <a name="m-ch-pull"/>GThreadChannel:PullPacket()
### <a name="m-ch-clse"/>GThreadChannel:Close()

---

## <a name="m-pk"/>Metatable `GThreadPacket`

These are the functions available on objects returned by [`threading.newPacket()`](#user-content-g-th-newp).
The [Data functions](#user-content-data) are also available.

### <a name="m-pk-seek"/>GThreadPacket:Seek()
### <a name="m-pk-size"/>GThreadPacket:GetSize()
### <a name="m-pk-slce"/>GThreadPacket:Slice()
### <a name="m-pk-sett"/>GThreadPacket:SetFilter()
### <a name="m-pk-gett"/>GThreadPacket:GetFilter()

---

## <a name="data"/>Data functions

These functions apply to both `GThreadPacket` and `GThreadChannel` objects.

In the case of `GThreadChannel`:
- Write* functions use the outgoing packet of the channel object.
- Read* functions use the incoming packet of the channel object.

### <a name="data-sbte"/>Packet:..Byte()
### <a name="data-ssht"/>Packet:..Short()
### <a name="data-sint"/>Packet:..Int()
### <a name="data-slng"/>Packet:..Long()
### <a name="data-ubte"/>Packet:..UByte()
### <a name="data-usht"/>Packet:..UShort()
### <a name="data-uint"/>Packet:..UInt()
### <a name="data-ulng"/>Packet:..ULong()
### <a name="data-size"/>Packet:..Size()
### <a name="data-spfl"/>Packet:..Float()
### <a name="data-dbfl"/>Packet:..Double()
### <a name="data-data"/>Packet:..Data()
### <a name="data-strg"/>Packet:..String()
### <a name="data-func"/>Packet:..Function()
### <a name="data-type"/>Packet:..Type() \*
### <a name="data-tabl"/>Packet:..Table() \*
### <a name="data-vars"/>Packet:..Varargs() \*
### <a name="data-bool"/>Packet:..Bool() \*
