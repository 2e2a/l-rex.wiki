# Formatting using Markdown

Some of the text fields in L-Rex (e.g., the instructions, the consent form) allow you to use rich text formatting via Markdown. If you choose the item type "Rich text with markdown" in a study, Markdown is enabled in the items as well.

For example, you can make a word appear in _italics_ by enclosing it by underscores, or in **bold** by enclosing it by double asterisks, like this:

`**bold**`
`_italics_`

The text fields in L-Rex that allow Markdown formatting include a "preview" tab where you can see what the result will look like.

## Markdown features for text formatting

You can find an overview of the Markdown features and how to use them on [Wikipedia](https://en.wikipedia.org/wiki/Markdown#Example). The following features are supported:

- Headings and subheadings
- Text attributes like _italic_, **bold**, and `monospace`.
- Horizontal rules
- Bullet lists and numbered lists
- Links
- Images
- Block quotes

## HTML tags

In principle, Markdown allows to use some inline HTML tags (like `<br>`) as well. This is deactivated in L-Rex as it poses a potential security risk. Any HTML tags in your instructions or items will be removed upon saving/importing.

## Images

You can add images using the following syntax: `![Image-alt-tex](image-url.png "image title")`. If you want to add images, make sure they are uploaded to a web space of your choice and publically available.

Note that L-Rex is not specifically optimized for using images. The only potential problem that it handles is to shrink images whose size would exceed the page layout. When you use images, make sure to test your study in various scenarios, e.g., make sure that the images will be sufficiently visible also on mobile devices.