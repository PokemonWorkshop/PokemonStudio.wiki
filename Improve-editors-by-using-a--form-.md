Currently editors are still really complicated, they require refs/state which is not really the best thing to do.

One known fact is that `<form>` provide: access to all field data & validation functions. When the validation function of a `<form>` is called, it may focus the invalid form and provide the reason (in user's language).

We could use the following library to achieve our goals:
- https://github.com/react-hook-form/resolvers#zod
- https://github.com/esamattis/react-zorm
- Home made library

The most important part is:
1. The form should never re-render if there's no new state (adding an error message, blocking a submit button, etc...)
2. We should be able to rely on our entity definition (we should use [pick](https://zod.dev/?id=pickomit) to choose the required fields).
3. The handleSubmit/validation function may be used in `canClose`/`onClose` function of the editors.
4. Optional but best: we should use zod meta-data to define form restrictions (pattern, min, max, etc...)

Before starting implementing all of that we should test those library to see which one is the best to use.