# The BeyondRM Editor.

The Editor aspect of the BeyondRM infrastructure is what is used to create, edit, and manage a classic RPG game; we are intending to incorporate ease-of-use, to the extent possible. While not in any respect a copy of "the other rpg makers" out there, this will be far more extensible.

## Inception.

No, this isn't some overblown movie reference. The inception of this idea is that, while game-makers and -editors such as Enterbrain's RPG Maker VX, VX Ace, and so on, are quite capable &mdash; for the total number of scripting possibilities, a vast number of these would be better served being more directly "plugged into" the infrastructure of the editor, project, and overall platform of it all, rather than "merely" scripting assets.

Do not misunderstand, we are not against scripting as a general rule; it is only that, in starting something anew, I wished to incorporate an innate extensibility into the core of the modular pieces. Since this is being written primarily in Java, a peek into Java's own docs pages gives the result of learning the SPI and implementation features; this means the core interfaces can be designed into the modules, and third parties can author (if so inclined) additional Java libraries which add in their desired customizations and new game-systems, as necessary.

And so, the idea to create "yet another" RPG/classic game editor, engine, and platform came into existence. Initially, it was meant to be only a two-repository separation of the editor and engine; however, it soon became apparent that a little more modularity was needed. This "editor" infrastructure is in it, but much of it is *not* generic editor-infrastructure, but actual *project* infrastructure. Likewise, the engine became split into the engine-core components, and the engine-platform components, simplified to Engine and Platform, respectively.

## Um, About That Other...

Yes, I know. It still exists; I cannot change that fact.

Also, at some point it would be important to go over [pronouns and addressing](pronouns), for what **I** and **we** mean.
