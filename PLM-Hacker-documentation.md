Here are some quick notes about how to hack on PLM. The documentation
is a bit sparse, but that's a wiki. Feel free to improve it ;)

## Git workflow

The main thing for now is that the git worflow we are aiming at should
follow the classical GitHub one. See for example
[[https://github.com/diaspora/diaspora/wiki/Git-Workflow]]

## Modifying lessons

The lessons integrated into the tool are quite complicated to edit and
maintain. This is because they are translated between several human languages,
and also because they are used for all supported programming
language. About the translation between human language, you should
only edit the english HTML, **never edit the translated HTML**. If you do
so, your work will get lost the next time that the translated HTML is
regenerated with po4a. Check the next section to see how to change the
french texts.