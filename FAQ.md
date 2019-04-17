# Frequently Asked Questions

##### What is the scope of the project?

The main goal of this project is to deliver a fully featured Org parser. "Fully
featured" or "feature complete" means that it should be able to do all the
things that original Emacs org-mode parser is capable of doing. Because Org
syntax is context-sensitive and not documented well-enough this project uses
original implementation as a blueprint (i.e. almost 1-to-1  rewrite).


##### What is on the roadmap?

This is what has been visualized so far:

Milestone 0.1 - parser that produces a parse tree by reading a buffer from the beginning to the end.

Milestone 0.2 - serialize parse tree back to Org canonical syntax.

Milestone 0.3 - incremental parsing, updating only parts of parse tree that were changed.


##### Why GPL license?

Org-mode and Emacs are licensed under GPL. GPL code rewritten in different language
is considered to be a derivative so it has to be GPL too.


##### Will feature X be supported?

org-rs project is currently focused on a parser for Org syntax. It's only job
is to produce a fully featured parse tree and serialize it back to canonical
Org syntax. It is planned to have all the features of the Emacs's original
parser `org-element`. All other features are out of scope for now. The reason
for this is that parser is a bedrock for everything else, without it it's
premature to plan other features. Once parser is finished the scope of the
project will be re-evaluated.


##### Are common org addons planned to be covered? 

Not at the moment. But the whole purpose of
writing a feature-complete Org parser is to enable opensource community to
develop all kinds of tools and addons on top of it. 


##### How to get started? Where Can I find examples?

The project is in early development stage. Usage examples will be added as soon
as the work on the core of the parser is complete.


##### Will there be a command line tool?

Yes. It will be included as a part of usage examples.
