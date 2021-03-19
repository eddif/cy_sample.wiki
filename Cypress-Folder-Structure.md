Test

    cypress
    ├── fixtures                  # static or generated data used in tests
        ├── api-mocks             # api mock objects 
        ├── db-seeds              # db files used by generator (cy.task)
        ├── ui-assets             # videos, images used in tests 

    ├── integration               # spec files - broken down by page/feature
        └── pages

    ├── plugins

    ├── support
        ├── api                
        ├── pages

    ├── util
        ├── api
        ├── pages
        ├── generators
          ├── collections

    ├── downloads*
    ├── screenshots*
    ├── videos*
    └── reports*