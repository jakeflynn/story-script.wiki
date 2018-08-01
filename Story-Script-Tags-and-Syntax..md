# Syntax
Story Script began with the intention of creating a scriptable dialogue system that read something like a screenplay. Of course, with branching dialogue it's never so simple, but the syntax is at least succint:

#### Tags are wrapped in brackets [] and end with [/]
> [alert] This is an alert [/]

#### Multiple Lines are allowed
> [alert]<br />
> This is also an alert<br />
> [/]

#### Nested Tags are not
> [alert]<br />
> This will generate an error in the plugin! <br />
> [dialogue] This tag shouldn't be here! [/] <br />
> [/]

#### Metadata stores variables in JSON syntax and is denoted with {}
> [dialogue] {name:"John", mood:"intrigued"} <br />
>            Hello, I am intrigued according to the metadata. <br />
> [/]

#### Choices are nested inside prompt tags, carry links to other nodes and are denoted like so:
> [prompt] {name:"John", branch:"b1", id:"root"}<br />
> How is your day today? <br />
> (choice choiceName: It's great! @link:node1@) <br />
> (choice alsoValidChoiceName: It's Terrible! @link:node2@) <br />
> (choice youCanCallTheseWhateverYouWant: Don't talk to me, peasant! @link:node1@) <br />
> [/]

# Tag Descriptions
### [alert] ... [/]
Alert tags are intended to create system messages. In the unity plugin, alert tags spawn a message box with a solitary confirmation button.

### [dialogue] ... [/]
Dialogue tags are used to create chunks of exposition to relay to the user. They are great for breaking up large walls of text that doesn't require a user response. In the unity plugin, dialogue elements are added to the element queue by default, but can be added to the branch system with the right metadata.

### [prompt] ... [/]
Prompt tags are an essential way to receive input from the user in the form of multiple choice dialogues. Choices are denoted with a special syntax covered in the appropriate section. In the unity plugin, prompts are not queued by default as the majority of them will be called from the branch system.

### [wait] ... [/]
Wait tags tell the parser to halt execution of the queue until told to start again. In the unity plugin, resuming is achieved by calling Next() on the StoryEngine object. 

### [branch] ... [/]
Branch tags are used to enter the branch and node specified in the metadata. These are good for revisiting nodes in the branch system without scripting them again.