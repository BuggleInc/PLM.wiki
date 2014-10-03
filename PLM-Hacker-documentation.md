Here are some quick notes about how to hack on PLM. The documentation
is a bit sparse, but that's a wiki. Feel free to improve it ;)

## Git workflow

The main thing for now is that the git worflow we are aiming at should
follow the classical GitHub one. See for example
[[https://github.com/diaspora/diaspora/wiki/Git-Workflow]]

## Modifying lessons

The lessons integrated into the tool are quite complicated to edit and
maintain. This is because they are translated between french and
english, and also because they are used for all supported programming
language. About the translation between human language, you should
only edit the english HTML, **never edit the french HTML**. If you do
so, your work will get lost the next time that the french HTML is
regenerated with po4a. Check the next section to see how to change the
french texts.

About sharing the text between Java and Python, we have something
working, but it's not very satisfying. It may well change in the
future (see [[https://github.com/oster/PLM/issues/37]] for example).
For now, we use the HTML class attribute of elements to separate the
progLangs. But Java CSS support is to weak to use it directly, so we
have to actually kill the parts destinated to other languages (that's
done in PlmHtmlEditorKit). It's hackish, not really robust and kinda
cumbersome to use. In particular, you cannot use the tag because the
EditorKit don't seem to seem them (don't ask why). As a result, we had
to duplicate whole paragraphs just to change one word.

Again, I guess that this way of doing things will change at some
point, but you now know how to edit the files for now.
