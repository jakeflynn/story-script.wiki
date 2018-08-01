# Tag Descriptions
### [alert] ... [/]
Alert tags are intended to create system messages. In the unity plugin, alert tags spawn a message box with a solitary confirmation button.

### [dialogue] ... [/]
Dialogue tags are used to create chunks of exposition to relay to the user. They are great for breaking up large walls of text that doesn't require a user response. In the unity plugin, dialogue elements are added to the element queue by default, but can be added to the branch system with the right metadata.

### [prompt] ... [/]
Prompt tags are an essential way to receive input from the user in the form of multiple choice dialogues. Choices are denoted with a special syntax covered in the appropriate section. In the unity plugin, prompts are not queued by default as the majority of them will be called from the branch system.

### [wait] ... [/]