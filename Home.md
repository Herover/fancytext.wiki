# Documentation
Welcome to the fancytext wiki!

Documentation tbd, for now use this guide on how to convert a system using RichText.

# Step 0
As a base we use [Exho1's eChat](https://github.com/Exho1/eChat). Final code can be found at [this fork](https://github.com/Herover/echat/tree/master).

# Step 1
Change line 134 to from `eChat.chatLog = vgui.Create("RichText", eChat.frame)` to `eChat.chatLog = vgui.Create("DFancyText", eChat.frame)`.

# Step 2
The chatbox is already "fancy" but doesn't scroll down when new messages have been added.

Add `eChat.chatLog:GotoTextEnd()` to line 410 and 425. Congratulations you now have a chatbox almost identical to what you started with!

# Step 3
Since DFancyText elements aren't limited to text, we can add avatars.

At line 392 right after eChat appends timestamps and before appending nicknames and tags (or somewhere else you prefer) paste the following lines:

	eChat.chatLog:AppendFunc(function(h)
		local panel = vgui.Create( "AvatarImage" )
		panel:SetSize(h, h)
		panel:SetPlayer( ply, 16 )
		return {panel = panel, h = h, w = h}
	end)

`AppendFunc` is new from the original RichText element. It allows passing a function which takes lineheight as a parameter. The function must return fields `panel`, `w` and `h`. Panel is obviously a panel, `w` is the width the panel requires and `h` is the height (at the time writing, `h` doesn't change anything, but the parameter `h` is a good value to use).