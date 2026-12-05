# TodoApiTest

A simple Todo API coding test.

## The task

Build a small API for managing a todo list.

A starting project is in `src/TodoApi`, with an empty `TodoController`. A test project is in `tests/TodoApi.Tests`.

## What it should do

Users of the API should be able to:

- Add a todo
- See all their todos
- See a single todo
- Change a todo
- Mark a todo as done
- Remove a todo

## Things to think about

- What does a todo look like? What information should it hold?
- What should happen when something goes wrong, such as asking for a todo that does not exist, or sending bad data?
- How will you show that it works?

## If you have time

- Filter todos, for example only the ones that are not done yet
- Give todos a due date
- Keep the todos somewhere so they are still there after a restart

## Notes

- There is no single right answer. Make the choices you think are sensible and be ready to talk about them.
- Ask questions at any time.
- Talk through what you are doing as you go.
- You can use any packages or tools you like.

## Running the project

```
dotnet build
dotnet run --project src/TodoApi
dotnet test
```
