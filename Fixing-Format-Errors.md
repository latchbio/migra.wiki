## Did Migra Output a misformatted sql file? Use the following steps to fix the problem
1. Replicate the bug. In the [vacuole project](https://github.com/latchbio/vacuole) use `just pgcli-dev #and local` to generate a violating diff (After setup, off course). Run this [command](https://github.com/latchbio/migra/blob/b510c99b0cea9a99bba0c385c2bddb0c5622bc12/.vscode/launch.json#L16) in VSCode to get diffs between local and dev quickly.

2. Go through the [`Migration#add_all_changes`](https://github.com/latchbio/migra/blob/b510c99b0cea9a99bba0c385c2bddb0c5622bc12/migra/migra.py#L83) method. In the VSCode debugger start watch critical function attributes. Typically the offending instruction will be pretty unique so creating a watcher similar to:
```python
'CREATE OR REPLACE function' in self.sql
```
Will typically clue you in to the change instruction that needs to be wrapped.

3. Create a new function in [`Formatter`](https://github.com/latchbio/migra/blob/b510c99b0cea9a99bba0c385c2bddb0c5622bc12/migra/formatter.py#L3) class. Optionally, add an argument to the constructor to easily toggle the new formatter. This will make it easier to configure and view diffs.

4. Then wrap the offending instruction like [so](https://github.com/latchbio/migra/blob/b510c99b0cea9a99bba0c385c2bddb0c5622bc12/migra/migra.py#L119).

5. Remove break points and keep editing the function until you come to a output that is reliable. As a best practice, ensure that the regex sub or match is able to take in arbitrary spaces (`/\s+/`)

6. For an example, view this [PR](https://github.com/latchbio/migra/pull/4).

 