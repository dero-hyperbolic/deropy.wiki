Welcome to the deropy wiki!

# Why did I start working on Deropy

I have been a silent member of the dero community for some time now, and I finally started to have time to work on all the projects I had in my mind. After speding some time write a smart-contract for a fairly complexe one, I realised that if I wanted to make anything truly serious, I had to walk away from a pure DVM-Basic implementation.

The language itself is not hard, but writing (complex) logic is convoluted. Also testing can become a burden as their no true support for unit test, integration tests or even continuous integration (CI/CD)

# What is Deropy

**Deropy** aim to become a toolbox for the dero community.

It leverage the simplicity of the python language and try to solve the problem briefly describe above. One could also call it a *Framework*. Bellow you will find the list of tools / commands that deropy is providing (or will provide in the future)

- [ ] (framework) - Write Smart-Contract in python
- [ ] (framework) - Simulate your smart-contract (as simple as executing a python script)
- [ ] (framework) - Write unit-tests or testing scenario for your smart-contract
- [ ] (commands) - Generate a python API to interact with your smart-contract
- [ ] (commands) - Deploy your smart-contract to the simulator
- [ ] (commands) - Transpile your python smart-contract into DVM-BASIC

I would also like to provide some interesting features

- [ ] Provide templates for the different community standard (both in DVM-BASIC and Python)
- [ ] Standard library: Provide some sort of standard library of function that can be use into s smart-contract, the list below show some of my idea, and could / must be augmented
  - **Arrays functions**: A series of function that allow one to create and manipulate "arrays" in an efficient way.
  - **fix point arithmetic**: Since we can only manipulate integer, a lot of computation must be done using fixed point arithmetic. Not hard, but definitly tiresome
  - **Miscaleous**: Here might be **your** idea

- [ ] Dispenser: A NFT Collection minter to properly generate NFT collections with thousands of files
