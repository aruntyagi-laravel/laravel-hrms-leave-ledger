# Laravel HRMS Leave Ledger

A small, framework-friendly pattern for storing leave balances in a Laravel HRMS as a ledger instead of a single balance column. It makes accruals, carry forward, lapse and encashment auditable.

## Why a ledger

A single `leave_balance` column cannot explain how a balance was reached. Auditors, HR and employees all ask that question. A ledger answers it.

## Table

```php
Schema::create('leave_transactions', function (Blueprint $table) {
    $table->id();
    $table->foreignId('employee_id')->constrained();
    $table->foreignId('leave_type_id')->constrained();
    $table->decimal('days', 5, 2); // positive = credit, negative = debit
    $table->string('reason');      // accrual, carry_forward, applied, lapse, encashment
    $table->nullableMorphs('source');
    $table->date('effective_on');
    $table->timestamps();
    $table->unique(['employee_id', 'leave_type_id', 'reason', 'effective_on'], 'leave_tx_idempotent');
});
```

## Balance query

```php
public function balance(Employee $e, LeaveType $t, ?Carbon $on = null): float
{
    return (float) LeaveTransaction::where('employee_id', $e->id)
        ->where('leave_type_id', $t->id)
        ->where('effective_on', '<=', $on ?? now())
        ->sum('days');
}
```

## Monthly accrual (idempotent)

```php
LeaveTransaction::firstOrCreate([
    'employee_id' => $e->id,
    'leave_type_id' => $earned->id,
    'reason' => 'accrual',
    'effective_on' => now()->startOfMonth(),
], ['days' => 1.5]);
```

## Year end

For each employee: read the balance, write a `lapse` debit for anything above the carry-forward limit, and a `carry_forward` credit in the new year. Nothing is overwritten.

## Notes

- Keep policy limits on `leave_types`, not in code
- Cache balances if needed, but treat the ledger as the source of truth
- Indian leave rules (EL, CL, SL, comp-off, sandwich rules) fit this model well

---

Written by Arun Tyagi, Laravel developer in Noida, India. I use this pattern in the HRMS systems I build: [HRMS software development](https://aruntyagi.com/solutions/hrms-hrm-software). Website: [aruntyagi.com](https://aruntyagi.com/)
