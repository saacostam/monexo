# Forms

This document explains the architecture and patterns used for forms in the application.

---

Forms are implemented using **react-hook-form** as the form state manager and **Zod** as the validation schema library.

## Architecture and Layering

- A custom hook wraps the standard `useForm` hook from react-hook-form, integrating the Zod schema validator via `zodResolver`.
- The form hook manages form state, validation, and provides the API expected by react-hook-form.
- The form UI is a separate reusable React component that accepts the form hook return value and renders inputs with validation state.
- Form components live in the UI layer, while the form hooks live in the app layer.
- This separation allows the same form UI to be used for different use cases such as create vs update.

## Validation

- Validation schemas are defined using Zod.
- The `zodResolver` adapter integrates Zod with react-hook-form validation.
- Validation errors are surfaced as form field errors.

## Error Handling

- Domain errors from API clients or adapters are mapped to form errors using a utility function `FormUtils.handleApiErrors`.
- This utility sets root-level errors and field-specific errors using react-hook-form's `setError` method.
- Root errors are displayed as alerts, field errors inline with inputs.

## Example: Simple Form

### Form Hook

```typescript
const schema = z.object({
	name: z.string().min(1, "Required"),
});

type FormData = z.infer<typeof schema>;

function useSimpleForm() {
	return useForm<FormData>({
		defaultValues: { name: "" },
		resolver: zodResolver(schema),
	});
}
```

### Form UI Component

```tsx
function SimpleForm({ form, onSubmit, isPending }) {
	const errors = form.formState.errors;
	const rootErrorMessage = errors.root?.message;

	return (
		<form onSubmit={form.handleSubmit(onSubmit)}>
			<input
				{...form.register("name")}
				placeholder="Name"
				aria-invalid={!!errors.name}
			/>
			{errors.name && <p role="alert">{errors.name.message}</p>}
			{rootErrorMessage && <p role="alert">{rootErrorMessage}</p>}
			<button type="submit" disabled={isPending}>
				Submit
			</button>
		</form>
	);
}
```

### Usage

```tsx
function CreateContent({ onError, onSuccess, onSettled }) {
	const form = useSimpleForm();

	const onSubmit = (data) => {
		// Perform create mutation
	};

	function onErrorHandler(error) {
		FormUtils.handleApiErrors({
			error,
			setError: form.setError,
		});
		// Additional error handling (notifications, logging, etc.)
	}

	return <SimpleForm form={form} onSubmit={onSubmit} isPending={false} />;
}

function UpdateContent({ expense, onError, onSuccess, onSettled }) {
	const form = useSimpleForm();

	const onSubmit = (data) => {
		// Perform update mutation
	};

	function onErrorHandler(error) {
		FormUtils.handleApiErrors({
			error,
			setError: form.setError,
		});
		// Additional error handling (notifications, logging, etc.)
	}

	return <SimpleForm form={form} onSubmit={onSubmit} isPending={false} />;
}
```

---

This pattern promotes reuse, separation of concerns, and consistent error handling in forms.
