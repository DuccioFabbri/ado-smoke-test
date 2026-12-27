# ADO Smoke Test - Add multiplication

## Objective

Extend the existing calculator module with a multiplication function.

## Requirements

1. Add `multiply(a: int, b: int) -> int` to `calculator.py`.
2. The function must return the product of its two arguments.
3. Add tests for:
   - positive integers;
   - negative integers;
   - multiplication by zero.
4. Preserve the existing `add()` implementation and its tests.
5. Keep the implementation simple and consistent with the existing code.

## Constraints

- Do not introduce external dependencies.
- Do not perform unrelated refactoring.
- Do not change the project structure.
- Do not modify the ADO repository.
- Do not create Git commits or branches.
- Implement only what is required by this task.

## Validation

Run the complete pytest suite from the project workspace.

All existing and new tests must pass.

## Review expectations

Evaluate the implementation against the objective and observable behavior.

Approve by default when:
- all requirements are satisfied;
- existing behavior is preserved;
- relevant tests pass;
- no concrete functional defect or significant regression is identified.

Do not require optional tests, unrelated refactoring, stylistic changes,
or additional features.
