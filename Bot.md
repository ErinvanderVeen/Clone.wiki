# Bots
Unlike in [Huginn](https://github.com/huginn/huginn), bots (agents) in Clone are implicitly forced to abide to a certain protocol.
The Clone master program never checks if the bots abide to this protocol standard, but it might, in the future, inject meta data into the JSON structure.
This also means that bots be resistant to additions in the JSON structure that they receive as input.

## JSON In
```JSON
{
	"time_sent": "$TIME",
	"parent": "$PARENT_BOT_NAME",
	"message": "$MESSAGE"
}
```

## JSON Out
```JSON
{
	"messages" : [
		"$MESSAGE1",
		"$MESSAGE2"
	]
}
```