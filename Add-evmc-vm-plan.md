# Job 1

- ### Add rule for create evmc-vm
    - [**oasis-parity**/ethcore/src/factory.rs](https://github.com/oasislabs/oasis-parity/blob/ekiden/ethcore/src/factory.rs)
    - [**openethereum**/ethcore/trie-vm-factories/src/lib.rs](https://github.com/openethereum/openethereum/blob/master/ethcore/trie-vm-factories/src/lib.rs)
```rust
if schedule.wasm.is_some()
  && params.code.as_ref().map_or(false, |code| {
    code.len() > 4 && &code[0..4] == WASM_MAGIC_NUMBER
  }) {
  Box::new(WasmInterpreter)
} else {
  self.evm.create(&params.gas)
}
```

- ### implement evmc-vm for vm trait
    - [**oasis-parity**/ethcore/vm/src/lib.rs](https://github.com/oasislabs/oasis-parity/blob/ekiden/ethcore/vm/src/lib.rs)
    - [**openethereum**/ethcore/vm/src/lib.rs](https://github.com/openethereum/openethereum/blob/master/ethcore/vm/src/lib.rs)
```rust
fn exec(&mut self, params: ActionParams, ext: &mut Ext) -> Result<GasLeft>;
```

# Job 2

- ### Hook evmc host functions to externalities
    - oasis-parity
        - [**oasis-parity**/ethcore/vm/src/ext.rs](https://github.com/oasislabs/oasis-parity/blob/ekiden/ethcore/vm/src/ext.rs) (trait)
        - [**oasis-parity**/ethcore/src/externalities.rs](https://github.com/oasislabs/oasis-parity/blob/ekiden/ethcore/src/externalities.rs) (implementation)
    - openethereum
        - [**openethereum**/ethcore/vm/src/ext.rs](https://github.com/openethereum/openethereum/blob/master/ethcore/vm/src/ext.rs) (trait)
        - [**openethereum**/ethcore/machine/src/externalities.rs](https://github.com/openethereum/openethereum/blob/master/ethcore/machine/src/externalities.rs) (implementation)



