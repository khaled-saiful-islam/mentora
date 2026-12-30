# Contributing to Mentora

Mentora is a learning platform for teachers, students and parents. Children use it, so safety and clear words come first.

## Set up

You need Docker and `make`. Nothing else.

```bash
git clone https://github.com/khaled-saiful-islam/mentora.git && cd mentora
cp .env.example .env     # then set LLM_API_KEY
make up                  # http://localhost:8300, sign in with admin / admin
make demo                # a teacher, three students and a parent, with work to try. It prints their sign-ins
make dev                 # hot reload on http://localhost:8303, while you code
```

If a port is taken, change it in `.env`.

The tests use a fake model, so they need no key and cost nothing.

## Find something to do

- Issues marked [good first issue](https://github.com/khaled-saiful-islam/mentora/labels/good%20first%20issue) are small and say where to look.
- [docs/features/](docs/features/README.md) has a document for every feature, most of them with known limits. Any of those can be a good change.
- For something bigger, open an issue first, so we can agree on it before you spend time.

## Rules that matter most

1. **Children's safety.** Student chat keeps its guardrails ([032](docs/features/032-guardrails.md)). Never put a real child's data in tests, screenshots or issues: use `make demo`.
2. **Logic never imports FastAPI.** `api/` holds HTTP, everything else holds logic. A test fails the build if that drifts.
3. **Everything pluggable is a Protocol plus a registry.** Adding one is a new file and one registry line.
4. **Failure degrades, it never breaks the turn.**
5. **Text is never cut off.** It wraps. Check screens on a phone (390 px) too, and in light and dark.

[CLAUDE.md](CLAUDE.md) explains the code rules and conventions. It's written for AI assistants, but it's just as useful for people.

## Send a change

1. Make a branch from `main`.
2. Write a test, then the code.
3. Run `make test` and `make lint`. Both must pass. Run one `make test` at a time, because the tests share a database. They don't run on GitHub yet, so please run them yourself.
4. Update the feature's document if the behaviour changed.
5. Open a pull request that says what changed and why. Add a screenshot if it's something people see.

Commit messages look like `fix: a quiz with one question can be shared`.

## Found a security problem?

Please don't open a public issue. Write to the owner privately through their [GitHub profile](https://github.com/khaled-saiful-islam).
