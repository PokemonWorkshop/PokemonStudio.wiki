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

## Tests
### react-hook-form

Library tested inside Pokédex Editor.
Added lines:
```ts
const defaultValues = { height: form.height, weight: form.weight, species: getText(CREATURE_SPECIE_TEXT_ID, creature.id) }
  const {register,
    handleSubmit,
    formState: { errors, isValid }} = useForm({
      resolver: zodResolver(CREATURE_FORM_VALIDATOR.pick({ height: true, weight: true }).extend({ species: z.string().min(1) })),
      defaultValues
    });
    const formRef = useRef<HTMLFormElement>(null);

  console.log('refresh', { errors, isValid })
```
Edited lines:
```ts
<EmbeddedUnitInput step="0.01" lang="en" unit="m" type="number" {...register('height', { valueAsNumber: true })} />
//...
<EmbeddedUnitInput unit="kg" step="0.01" lang="en" type="number" {...register('weight', { valueAsNumber: true })} />
//...
<Input type="text"  {...register('species')} />
```

Results:
1. Form did not re-render more than necessary. Initialisation caused a re-render but that would be acceptable. (Could be the editor itself)
2. We can pick stuff from schema without a trouble, validation works.
3. Use form exports `formState.isValid` and `getValues` which forward exactly what we need.
4. The `register` function unfortunately does not guess anything from `zod` we still have to forward the props through `register` or the input element itself which could theoretically lead inconsistencies. Regardless, we could still build a utility that extrapolate the props.

### react-zorm

Library tested inside Pokédex Editor.
Added lines:
```ts
  const zo = useZorm("signup", CREATURE_FORM_VALIDATOR.pick({ height: true, weight: true }).extend({ species: z.string().min(1) }), {
    onValidSubmit(e) {
        e.preventDefault();
        alert("Form ok!\n" + JSON.stringify(e.data, null, 2));
    },
});
console.log(zo);
```

Results:
1. Did not re-render at all (it's not validating in real time)
2. We can use the entity schema
3. We can use `zo.validate()` and `zo.fields`, regardless it's not supporting number input properly so it never validates. (We shouldn't allow JSON files to put any kind of value and chain transformations in zod, that would be a huge mess).
4. It's not even giving input props so we have to do it ourselves, regardless that could be cleaner in some ways.