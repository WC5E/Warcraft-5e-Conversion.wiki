This doc should contain all the things needed to keep eye on how this Github project is set up. 

If you're not super familiar with Github, it is suggested that you read the "Using Github with the Project" part of the [Contributor Resources](https://github.com/Jihia/Warcraft-5e-Conversion/wiki/Contributor-Resources).

## Kanban Boards

The project uses a number of Kanban boards here on Github to keep track of issues. What to prioritize when, what is in the scope of a given release, and so forth. 

[Heroes' Handbook Kanban Board](https://github.com/Jihia/Warcraft-Heroes-Handbook/projects/2)

[Manual of Monsters Kanban Board](https://github.com/Jihia/Warcraft-Heroes-Handbook/projects/3)


## Branching Structure

This project uses a slightly different take on [feature branching](https://guides.github.com/introduction/flow/). Being an RPG book, the branches focus on where in the book changes are being made, and what changes they are. 

`<topic>/<branch-name>`

The `<topic>/` of the branch should be the section of the book affected. The `<branch-name>` should summarise the specific part being changed. Here are some that can be used (though it's not an exhaustive list; generally it should just be the category the changed content fits in).

`docs/`, `book/`, `race/`, `class/`, `spells/`, `feats/`, `monster/`

The following are good examples of branch names for the project:

* `docs/new-readme`

* `race/orc-traits-revisit`

* `spell/mage-release-2`

* `class/rebalance-warrior-features`

## Semantic Commit Messages

Commit messages and pull requests should try and follow a [Semantic Commits](https://www.conventionalcommits.org/en/v1.0.0-beta.4/) structure.

Again since this project is not a development project, but version control for a series of books, we're going to adapt the principles of Semantic Commits and apply it in a way that makes sense for the project.

In short, prefix your commit messages and pull request with the type of work that has been done. Including (but not necessarily limited to):

* `style:` - Changes made to the stylesheet for the book.

* `art:` - Art has been added or removed.

* `format:` - Text, content, or art has been positioned/adjusted.

* `text:` - Changes made to how something was written.

* `errata:` - Changes made are [errata](https://en.wikipedia.org/wiki/Erratum) that impact the game.

* `docs:` - Changes made to documentation, like the README.

* `wip:` - New addition to, or changes in, a WIP folder.

* `move/remove:` - Content moved between files, or removed entirely.