# Initial Structure

## Overview

Naming and relationships (via [nomnoml](https://nomnoml.com/)) to be potentially redefined but essentially a minimum viable structure to test with and build from.

![](https://nomnoml.com/image.svg?source=%23%20Models%0A%5BUser%7C%0A-%20timestamps%0A-%20username%0A%5D%0A%5BRetrospective%7C%0A-%20timestamps%0A-%20title%0A-%20phase%0A-%20summary%0A%5D%0A%5BNote%7C%0A-%20timestamps%0A-%20author%0A-%20section%0A-%20topic%0A-%20body%0A%5D%0A%5BSection%7C%0A-%20timestamps%0A-%20retrospective%0A-%20title%0A%5D%0A%5BTopic%7C%0A-%20timestamps%0A-%20retrospective%0A-%20title%0A%5D%0A%5BVote%7C%0A-%20timestamps%0A-%20voter%0A-%20topic%0A%5D%0A%5BActionItem%7C%0A-%20timestamps%0A-%20retrospective%0A-%20assignee%0A-%20complete%0A%5D%0A%23%20One%20to%20manys%0A%5BUser%5D-%5BNote%5D%0A%5BUser%5D-%5BVote%5D%0A%5BRetrospective%5D-%5BSection%5D%0A%5BRetrospective%5D-%5BTopic%5D%0A%5BRetrospective%5D-%5BActionItem%5D%0A%5BSection%5D-%5BNote%5D%0A%5BTopic%5D-%5BNote%5D%0A%5BTopic%5D-%5BVote%5D%0A%0A)

([Source](https://nomnoml.com/#view/%23%20Models%0A%5BUser%7C%0A-%20timestamps%0A-%20username%0A%5D%0A%5BRetrospective%7C%0A-%20timestamps%0A-%20title%0A-%20phase%0A-%20summary%0A%5D%0A%5BNote%7C%0A-%20timestamps%0A-%20author%0A-%20section%0A-%20topic%0A-%20body%0A%5D%0A%5BSection%7C%0A-%20timestamps%0A-%20retrospective%0A-%20title%0A%5D%0A%5BTopic%7C%0A-%20timestamps%0A-%20retrospective%0A-%20title%0A%5D%0A%5BVote%7C%0A-%20timestamps%0A-%20voter%0A-%20topic%0A%5D%0A%5BActionItem%7C%0A-%20timestamps%0A-%20retrospective%0A-%20assignee%0A-%20complete%0A%5D%0A%23%20One%20to%20manys%0A%5BUser%5D-%5BNote%5D%0A%5BUser%5D-%5BVote%5D%0A%5BRetrospective%5D-%5BSection%5D%0A%5BRetrospective%5D-%5BTopic%5D%0A%5BRetrospective%5D-%5BActionItem%5D%0A%5BSection%5D-%5BNote%5D%0A%5BTopic%5D-%5BNote%5D%0A%5BTopic%5D-%5BVote%5D%0A%0A))

## Considerations

- Should objects retain creator/updater?
- Should changes be tracked (e.g. PaperTrail)?
- Sections are likely to have a lot of duplication (e.g. 4Ls)
- Topics might have some duplication

## Style

- Descriptive naming for models and attributes (e.g. owner or author instead of user)
- Idiomatic retrospective language and terms (e.g. action item instead of todo)
