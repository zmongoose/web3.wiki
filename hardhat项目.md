# 合约部署脚本
``` js
/* scripts/fundMeDeploy.js 合约部署文件 */
const { ethers } = require("hardhat")

async function main() {
    const fundMeFactory = await ethers.getContractFactory("FundMe")
    const fundMe = await fundMeFactory.deploy(100)
    await fundMe.waitForDeployment()
    console.log("contract deploy success:", fundMe.target)
}

main().then().catch((error) => {
    console.error(error)
    process.exit(0)
})
```
# hardhat.config.js 配置脚本

```js
require("@nomicfoundation/hardhat-toolbox");

/** @type import('hardhat/config').HardhatUserConfig */
module.exports = {
  solidity: "0.8.28",
};
```

若使用外部的测试网络进行合约测试，可以到一些测试网络上注册账号，例如，Alchemy上注册账号，于是得到https，和ApiKey
![](https://p.sda1.dev/23/f9b3e7a6b0f03bf13763e08cbdeea613/alchemy1.png)

```javascript
npx hardhat run .\scripts\deployFundMe.js --network sepolia
contract deploy success: 0x2898E26718Fb36e64E4F41d8A5D88A81d45b6b22
```
查询合约：https://sepolia.etherscan.io/address/0x2898E26718Fb36e64E4F41d8A5D88A81d45b6b22

# 密码加密
## .env
.env保存敏感信息
```js
SEPOLIA_URL="XXX"
SEPOLIA_KEY="SSS"
```

* npm install dotenv --save-dev
```js
require("@nomicfoundation/hardhat-toolbox");
require("dotenv").config()

/** @type import('hardhat/config').HardhatUserConfig */
const SEPOLIA_URL = process.env.SEPOLIA_URL
const SEPOLIA_KEY = process.env.SEPOLIA_KEY

module.exports = {
  solidity: "0.8.28",
  networks: {
    sepolia: {
      url: SEPOLIA_URL,
      accounts: [SEPOLIA_KEY],
    }
  }
};
```
* npm install @chainlink/env-enc --save-dev

设置密码：
* npx env-enc set-pw

Enter the password (input will be hidden): *

设置变量名密码

* npx env-enc set

分别设置SEPOLIA_URL, SEPOLIA_KEY，生成的.env-enc中
```js
SEPOLIA_URL: ENCRYPTED|QZOuDDsqqU6iUR17ZdzkIFVE7szovosZASDY7rkAfT2t1YdVUfQsExTQ1I8H96Zg12rR1Ir+Fg+7kiiH2abtOLz7FM5e0lKIHRfGDj0c7MOEXpAidh9OF/e6FkhkHjEcMHeFPlv1E0oMZK24lp4KPj9IV7k6
SEPOLIA_KEY: ENCRYPTED|3P44C7BhYnQBcsxbWrCPZL2XBKovip05CTDq8ulH6CyHXOTvV5ypDqrZTxH+pXTcwPQga8xSq2VmzpLCdVxpBGFP9V57ZsfjLm7piTcml1MFH0Ohxt4DykzULnMbdSUKTXCCPZSmzFS9Y2+E01fCEQ==
```
```js
require("@nomicfoundation/hardhat-toolbox");
require("@chainlink/env-enc").config()

/** @type import('hardhat/config').HardhatUserConfig */
const SEPOLIA_URL = process.env.SEPOLIA_URL
const SEPOLIA_KEY = process.env.SEPOLIA_KEY

module.exports = {
  solidity: "0.8.28",
  networks: {
    sepolia: {
      url: SEPOLIA_URL,
      accounts: [SEPOLIA_KEY],
    }
  }
};
```
部署合约成功

* npx hardhat run .\scripts\deployFundMe.js --network sepolia

contract deploy success: 0xA1001dF24c1D90c3b399d732feed1Ce0b333ba63

# 合约验证

https://hardhat.org/hardhat-runner/plugins/nomicfoundation-hardhat-verify
```
npx hardhat verify --network sepolia 0xA1001dF24c1D90c3b399d732feed1Ce0b333ba63 "100"
[INFO] Sourcify Verification Skipped: Sourcify verification is currently disabled. To enable it, add the following entry to your Hardhat configuration:

sourcify: {
  enabled: true
}

Or set 'enabled' to false to hide this message.

For more information, visit https://hardhat.org/hardhat-runner/plugins/nomicfoundation-hardhat-verify#verifying-on-sourcify
hardhat-verify found one or more errors during the verification process:

Etherscan:
You are trying to verify a contract in 'sepolia', but no API token was found for this network. Please provide one in your hardhat config. For example:       

{
  ...
  etherscan: {
    apiKey: {
      sepolia: 'your API key'
    }
  }
}

See https://etherscan.io/apis
```

需要到 etherscan.io 官方网站，注册账号获得api key token
```js
require("@nomicfoundation/hardhat-toolbox");
require("@chainlink/env-enc").config()

/** @type import('hardhat/config').HardhatUserConfig */
const SEPOLIA_URL = process.env.SEPOLIA_URL
const SEPOLIA_KEY = process.env.SEPOLIA_KEY
const ETHERSCAN_KEY = process.env.ETHERSCAN_KEY

module.exports = {
  solidity: "0.8.28",
  etherscan: {
    apiKey: ETHERSCAN_KEY
  },
  networks: {
    sepolia: {
      url: SEPOLIA_URL,
      accounts: [SEPOLIA_KEY],
    }
  }
};
```
* 网络问题
```
hardhat-verify found one or more errors during the verification process:

Etherscan:
A network request failed. This is an error from the block explorer, not Hardhat. Error: Connect Timeout Error
```
![](https://p.sda1.dev/23/8e0bdbeb81dd6de9ccaf91d516d9166d/a.png)

```
npx hardhat verify --network sepolia 0xA1001dF24c1D90c3b399d732feed1Ce0b333ba63 "100"
[INFO] Sourcify Verification Skipped: Sourcify verification is currently disabled. To enable it, add the following entry to your Hardhat configuration:

sourcify: {
  enabled: true
}

Or set 'enabled' to false to hide this message.

For more information, visit https://hardhat.org/hardhat-runner/plugins/nomicfoundation-hardhat-verify#verifying-on-sourcify
The contract 0xA1001dF24c1D90c3b399d732feed1Ce0b333ba63 has already been verified on the block explorer. If you're trying to verify a partially verified contract, please use the --force flag.
https://sepolia.etherscan.io/address/0xA1001dF24c1D90c3b399d732feed1Ce0b333ba63#code
```
![](https://p.sda1.dev/23/44a1370a3dc7c3dbaf9f863ac21550dd/b.png)

# 自动验证
```js
const { ethers } = require("hardhat")

async function main() {
    const fundMeFactory = await ethers.getContractFactory("FundMe")
    const fundMe = await fundMeFactory.deploy(100)
    await fundMe.waitForDeployment()
    console.log("contract deploy success:", fundMe.target)

    await fundMe.deploymentTransaction().wait(5)

    await hre.run("verify:verify", {
        address: fundMe.target,
        constructorArguments: [
            100
        ],
      });
}

main().then().catch((error) => {
    console.error(error)
    process.exit(0)
})
```
```
npx hardhat run .\scripts\deployFundMe.js --network sepolia
contract deploy success: 0x07ef5aa8198a8112D9764334c0D7A363184fB083
The contract 0x07ef5aa8198a8112D9764334c0D7A363184fB083 has already been verified on the block explorer. If you're trying to verify a partially verified contract, please use the --force flag.
https://sepolia.etherscan.io/address/0x07ef5aa8198a8112D9764334c0D7A363184fB083#code
```

# 与合约脚本交互
```js
// import ethers.js
// create main function
    // init 2 accounts
    // fund contract with first account
    // check balance of contract
    // fund contrat with second account
    // check balance of contract
    // check mapping
// execute main function

const { ethers } = require("hardhat")

async function main() {
    const fundMeFactory = await ethers.getContractFactory("FundMe")
    const fundMe = await fundMeFactory.deploy(180)
    await fundMe.waitForDeployment()
    console.log("contract deploy success:", fundMe.target)


    if( hre.network.config.chainId == 11155111 && process.env.ETHERSCAN_KEY) {
        console.log("Waiting for 5 confirmations")
        await fundMe.deploymentTransaction().wait(5)
        await verifyFundMe(fundMe.target, [180])
    } else {
        console.log("verification skipped...")
    }

    // init 2 accounts
    const [firstAccount, secondAccount] = await ethers.getSigners()
    console.log(firstAccount, secondAccount)

    // fund contract with first account
    const fundTx = await fundMe.fund({value:ethers.parseEther("0.05")})
    await fundTx.wait()

    // check balance of contract
    const balanceofContract = await ethers.provider.getBalance(fundMe.target)
    console.log(`balance of the contract is ${balanceofContract}`)

    // fund contract with second account
    const fundTxWithSecondAccount = await fundMe.connect(secondAccount).fund({value:ethers.parseEther("0.06")})
    await fundTxWithSecondAccount.wait()

    // check balance of contract
    const balanceofContractAfterSecondFund = await ethers.provider.getBalance(fundMe.target)
    console.log(`balance of the contract is ${balanceofContractAfterSecondFund}`)

    // check mapping
    const firstAccountBalanceInFundMe = await fundMe.fundersToAmount(firstAccount.address)
    const secondAccountBalanceInFundMe = await fundMe.fundersToAmount(secondAccount.address)
    console.log(`Balance of first account ${firstAccount.address} is ${firstAccountBalanceInFundMe}`)
    console.log(`Balance of second account ${secondAccount.address} is ${secondAccountBalanceInFundMe}`)

}

async function verifyFundMe(fundMeAddr, args) {
    await hre.run("verify:verify", {
        address: fundMeAddr,
        constructorArguments: args
      });
}

main().then().catch((error) => {
    console.error(error)
    process.exit(0)
})
```
```
 npx hardhat run .\scripts\deployFundMe.js --network sepolia
contract deploy success: 0x2d0DD0aCcb5Fb98301cF4283E5FA57191d6ee535
Waiting for 5 confirmations
The contract 0x2d0DD0aCcb5Fb98301cF4283E5FA57191d6ee535 has already been verified on the block explorer. If you're trying to verify a partially verified contract, please use the --force flag.
https://sepolia.etherscan.io/address/0x2d0DD0aCcb5Fb98301cF4283E5FA57191d6ee535#code

HardhatEthersSigner {
  _gasLimit: undefined,
  address: '0xE175190B739aF7352C2EedABd6042e53813e2129',
  provider: HardhatEthersProvider {
    _hardhatProvider: LazyInitializationProviderAdapter {
      _providerFactory: [AsyncFunction (anonymous)],
      _emitter: [EventEmitter],
      _initializingPromise: [Promise],
      provider: [BackwardsCompatibilityProviderAdapter]
    },
    _networkName: 'sepolia',
    _blockListeners: [],
    _transactionHashListeners: Map(0) {},
    _eventListeners: [],
    _isHardhatNetworkCached: false,
    _transactionHashPollingTimeout: undefined
  }
} HardhatEthersSigner {
  _gasLimit: undefined,
  address: '0x6071e56Ea77120fD23F94B61425B458c85462E18',
  provider: HardhatEthersProvider {
    _hardhatProvider: LazyInitializationProviderAdapter {
      _providerFactory: [AsyncFunction (anonymous)],
      _emitter: [EventEmitter],
      _initializingPromise: [Promise],
      provider: [BackwardsCompatibilityProviderAdapter]
    },
    _networkName: 'sepolia',
    _blockListeners: [],
    _transactionHashListeners: Map(0) {},
    _eventListeners: [],
    _isHardhatNetworkCached: false,
    _transactionHashPollingTimeout: undefined
  }
}
balance of the contract is 50000000000000000
balance of the contract is 110000000000000000
Balance of first account 0xE175190B739aF7352C2EedABd6042e53813e2129 is 50000000000000000
Balance of second account 0x6071e56Ea77120fD23F94B61425B458c85462E18 is 60000000000000000
```
# hardhat任务
![](https://p.sda1.dev/23/bf99d4710f2475a5d27fff0419e4d8cd/c.png)

tasks添加任务
```js
const { task } = require("hardhat/config")

task("deloy-fundme").setAction(async(taskArgs, hre) => {
    const fundMeFactory = await ethers.getContractFactory("FundMe")
    const fundMe = await fundMeFactory.deploy(180)
    await fundMe.waitForDeployment()
    console.log("contract deploy success:", fundMe.target)


    if( hre.network.config.chainId == 11155111 && process.env.ETHERSCAN_KEY) {
        console.log("Waiting for 5 confirmations")
        await fundMe.deploymentTransaction().wait(5)
        await verifyFundMe(fundMe.target, [180])
    } else {
        console.log("verification skipped...")
    }
})

async function verifyFundMe(fundMeAddr, args) {
    await hre.run("verify:verify", {
        address: fundMeAddr,
        constructorArguments: args
      });
}

module.exports = {}
```
```
AVAILABLE TASKS:

  check                 Check whatever you need
  clean                 Clears the cache and deletes all artifacts
  compile               Compiles the entire project, building all artifacts
  console               Opens a hardhat console
  coverage              Generates a code coverage report for tests
  deloy-fundme
```

```js
const { task } = require("hardhat/config")
const { ethers } = require("hardhat")

task("interact-fundme").addParam("addr", "contract address").setAction(async(taskArgs, hre) => {
    const fundMeFactory = await ethers.getContractFactory("FundMe")
    const fundMe = fundMeFactory.attach(taskArgs.addr)

    // init 2 accounts
    const [firstAccount, secondAccount] = await ethers.getSigners()
    console.log(firstAccount, secondAccount)

    // fund contract with first account
    const fundTx = await fundMe.fund({value:ethers.parseEther("0.05")})
    await fundTx.wait()

    // check balance of contract
    const balanceofContract = await ethers.provider.getBalance(fundMe.target)
    console.log(`balance of the contract is ${balanceofContract}`)

    // fund contract with second account
    const fundTxWithSecondAccount = await fundMe.connect(secondAccount).fund({value:ethers.parseEther("0.06")})
    await fundTxWithSecondAccount.wait()

    // check balance of contract
    const balanceofContractAfterSecondFund = await ethers.provider.getBalance(fundMe.target)
    console.log(`balance of the contract is ${balanceofContractAfterSecondFund}`)

    // check mapping
    const firstAccountBalanceInFundMe = await fundMe.fundersToAmount(firstAccount.address)
    const secondAccountBalanceInFundMe = await fundMe.fundersToAmount(secondAccount.address)
    console.log(`Balance of first account ${firstAccount.address} is ${firstAccountBalanceInFundMe}`)
    console.log(`Balance of second account ${secondAccount.address} is ${secondAccountBalanceInFundMe}`)
})

module.exports = {}
```
```
 npx hardhat deloy-fundme --network sepolia
contract deploy success: 0x5c1e4d79c2A7a98DF424b152bD4D7428D2F91AFA
Waiting for 5 confirmations
The contract 0x5c1e4d79c2A7a98DF424b152bD4D7428D2F91AFA has already been verified on the block explorer. If you're trying to verify a partially verified contract, please use the --force flag.
https://sepolia.etherscan.io/address/0x5c1e4d79c2A7a98DF424b152bD4D7428D2F91AFA#code

PS C:\web3\Web3_tutorial> npx hardhat interact-fundme --addr 0x5c1e4d79c2A7a98DF424b152bD4D7428D2F91AFA  --network sepolia
HardhatEthersSigner {
  _gasLimit: undefined,
  address: '0xE175190B739aF7352C2EedABd6042e53813e2129',
  provider: HardhatEthersProvider {
    _hardhatProvider: LazyInitializationProviderAdapter {
      _providerFactory: [AsyncFunction (anonymous)],
      _emitter: [EventEmitter],
      _initializingPromise: [Promise],
      provider: [BackwardsCompatibilityProviderAdapter]
    },
    _networkName: 'sepolia',
    _blockListeners: [],
    _transactionHashListeners: Map(0) {},
    _eventListeners: []
  }
} HardhatEthersSigner {
  _gasLimit: undefined,
  address: '0x6071e56Ea77120fD23F94B61425B458c85462E18',
  provider: HardhatEthersProvider {
    _hardhatProvider: LazyInitializationProviderAdapter {
      _providerFactory: [AsyncFunction (anonymous)],
      _emitter: [EventEmitter],
      _initializingPromise: [Promise],
      provider: [BackwardsCompatibilityProviderAdapter]
    },
    _networkName: 'sepolia',
    _blockListeners: [],
    _transactionHashListeners: Map(0) {},
    _eventListeners: []
  }
}
balance of the contract is 50000000000000000
balance of the contract is 110000000000000000
Balance of first account 0xE175190B739aF7352C2EedABd6042e53813e2129 is 50000000000000000
Balance of second account 0x6071e56Ea77120fD23F94B61425B458c85462E18 is 60000000000000000
```

# 合约测试
## hardhat测试介绍
```js
const { ethers } = require("hardhat")
const { assert } = require("chai")

describe("test fundme contract", async function() {
    it("test if the owner is msg.sender", async function() {
        const [firstAccount ] = await ethers.getSigners()
        const fundMeFactory = await ethers.getContractFactory("FundMe")
        const fundMe = await fundMeFactory.deploy(100)
        await fundMe.waitForDeployment()
        assert.equal((await fundMe.owner()), firstAccount.address)
    })

    it("test if the datafeed is assigned correctly", async function() {
        const fundMeFactory = await ethers.getContractFactory("FundMe")
        const fundMe = await fundMeFactory.deploy(100)
        await fundMe.waitForDeployment()
        assert.equal((await fundMe.dataFeed()), "0x694AA1769357215DE4FAC081bf1f309aDC325306")
    })
})
```
```
npx hardhat test


  test fundme contract
    ✔ test if the owner is msg.sender (347ms)
    ✔ test if the datafeed is assigned correctly


  2 passing (358ms)
```
## hardhat deploy插件
* npm install -D hardhat-deploy
* npx hardhat help
```
AVAILABLE TASKS:

  ...
  deploy                Deploy contracts
```

在hardhat.config.js中添加
```js
require("hardhat-deploy")
```
新建deploy目录，目录下创建01-deploy-fund-me.js
```js
module.exports = async() => {
    console.log("this is deploy function")
}
```
```
PS C:\web3\Web3_tutorial> npx hardhat deploy
Nothing to compile
this is deploy function
```

```js
module.exports = async({getNamedAccounts, deployments}) => {
    const firstAccount = (await getNamedAccounts()).firstAccount
    const { deploy } = deployments
    console.log(`first account is ${firstAccount}`)

    await deploy("FundMe", {
        from: firstAccount,
        args: [100],
        log: true
    })

    console.log("this is deploy function")
}
```
```
PS C:\web3\Web3_tutorial> npx hardhat deploy
Nothing to compile
first account is 0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266
deploying "FundMe" (tx: 0x744ca4c5e934c8d366e434cd2b1068ba4e7a1726f94620ea9b53e09f208270ae)...: deployed at 0x5FbDB2315678afecb367f032d93F642f64180aa3 with 1346516 gas
this is deploy function
```

```js
const { ethers, deployments, getNamedAccounts } = require("hardhat")
const { assert } = require("chai")

describe("test fundme contract", async function() {
    let fundMe
    let firstAccount
    this.beforeEach(async function() {
        await deployments.fixture(["all"])
        firstAccount = (await getNamedAccounts()).firstAccount
        const fundMeDeployment = await deployments.get("FundMe")
        fundMe = await ethers.getContractAt("FundMe", fundMeDeployment.address)
    })
    it("test if the owner is msg.sender", async function() {
        await fundMe.waitForDeployment()
        assert.equal((await fundMe.owner()), firstAccount)
    })

    it("test if the datafeed is assigned correctly", async function() {
        await fundMe.waitForDeployment()
        assert.equal((await fundMe.dataFeed()), "0x694AA1769357215DE4FAC081bf1f309aDC325306")
    })
})
```
```js
module.exports = async({getNamedAccounts, deployments}) => {
    const firstAccount = (await getNamedAccounts()).firstAccount
    const { deploy } = deployments
    console.log(`first account is ${firstAccount}`)

    await deploy("FundMe", {
        from: firstAccount,
        args: [100],
        log: true
    })

    console.log("this is deploy function")
}

module.exports.tags = ["all", "fundme"];
```

## mock合约

contracts下创建mocks目录，引入MockV3Aggregator.sol
```js
// SPDX-License-Identifier: MIT

pragma solidity ^0.8.6;

import "@chainlink/contracts/src/v0.8/tests/MockV3Aggregator.sol";
```

mock合约部署脚本
```js
module.exports = async({getNamedAccounts, deployments}) => {
    const firstAccount = (await getNamedAccounts()).firstAccount
    const { deploy } = deployments

    await deploy("MockV3Aggregator", {
        from: firstAccount,
        args: [8, 300000000000],
        log: true
    })

    console.log("this is deploy function")
}

module.exports.tags = ["all", "mock"];
```

```
 npx hardhat deploy --tags mock
Nothing to compile
deploying "MockV3Aggregator" (tx: 0xddf4acc6d41be4d55b57cd5277ddf17b4669684408fcca04568b70ab51fcfed2)...: deployed at 0x5FbDB2315678afecb367f032d93F642f64180aa3 with 694833 gas
this is deploy function
```

# 添加配置文件

将一些常规配置放置到配置文件中
* 00-deploy-mock.js
```js
const { network } = require("hardhat")
const {DECIMAL, INIT_ANSWER, developmentChains} = require("../helper-hardhat-config")

module.exports = async({getNamedAccounts, deployments}) => {
    const firstAccount = (await getNamedAccounts()).firstAccount
    const { deploy } = deployments

    if (developmentChains.includes(network.name)) {
        await deploy("MockV3Aggregator", {
            from: firstAccount,
            args: [DECIMAL, INIT_ANSWER],
            log: true
        })
    } else {
        console.log("environment is not local, mock contract deployment is skipped...")
    }


    console.log("this is deploy function")
}

module.exports.tags = ["all", "mock"];
```

* 01-deploy-fund-me.js
```js
const { network } = require("hardhat")
const { networkConfig, developmentChains, LOCK_TIME } = require("../helper-hardhat-config")

module.exports = async({getNamedAccounts, deployments}) => {
    const firstAccount = (await getNamedAccounts()).firstAccount
    const { deploy } = deployments
    console.log(`first account is ${firstAccount}`)

    let dataFeedAddr
    if(developmentChains.includes(network.name)) {
        const mockV3Aggregator = await deployments.get("MockV3Aggregator")
        dataFeedAddr = mockV3Aggregator.address
    } else {
        dataFeedAddr = networkConfig[network.config.chainId].ethUsdDataFeed
    }

    const fundMe = await deploy("FundMe", {
        from: firstAccount,
        args: [LOCK_TIME, dataFeedAddr],
        log: true
    })

    if(hre.network.config.chainId == 11155111 && process.env.ETHERSCAN_KEY) {
        await hre.run("verify.verify", {
            address: fundMe.address,
            constructorArguments:[LOCK_TIME, dataFeedAddr]
        })
    } else {
        console.log("Network is not sepolia, verification skipped...")
    }

    console.log("this is deploy function")
}

module.exports.tags = ["all", "fundme"];
```

```
npx hardhat deploy --network sepolia --reset
Nothing to compile
environment is not local, mock contract deployment is skipped...
this is deploy function
first account is 0xE175190B739aF7352C2EedABd6042e53813e2129
deploying "FundMe" (tx: 0x623a39a349b24578781b59fd3f8d2686a430392951e73b83a94a836d7eea5d55)...: deployed at 0x2833e3402bD33c646611d10ff1c3Cc735E6D4e91 with 1348549 gas
The contract 0x2833e3402bD33c646611d10ff1c3Cc735E6D4e91 has already been verified on the block explorer. If you're trying to verify a partially verified contract, please use the --force flag.
https://sepolia.etherscan.io/address/0x2833e3402bD33c646611d10ff1c3Cc735E6D4e91#code
```

# 单元测试

利用mock合约进行单元测试，主要测试携带支付的场景

``` js
const { ethers, deployments, getNamedAccounts } = require("hardhat")
const { assert, expect } = require("chai")
const helpers = require("@nomicfoundation/hardhat-network-helpers")

const { developmentChains } = require("../helper-hardhat-config")

describe("test fundme contract", async function() {
    let fundMe
    let firstAccount
    let secondAccount
    let mockV3Aggregator
    let fundMeSecondAccount
    this.beforeEach(async function() {
        await deployments.fixture(["all"])
        firstAccount = (await getNamedAccounts()).firstAccount
        secondAccount = (await getNamedAccounts()).secondAccount

        const fundMeDeployment = await deployments.get("FundMe")
        mockV3Aggregator = await deployments.get("MockV3Aggregator")
        fundMe = await ethers.getContractAt("FundMe", fundMeDeployment.address)
        fundMeSecondAccount = await ethers.getContract("FundMe", secondAccount)
    })
    it("test if the owner is msg.sender", async function() {
        await fundMe.waitForDeployment()
        assert.equal((await fundMe.owner()), firstAccount)
    })

    it("test if the datafeed is assigned correctly", async function() {
        await fundMe.waitForDeployment()
        if(developmentChains.includes(network.name)) {
            assert.equal((await fundMe.dataFeed()), mockV3Aggregator.address)
        } else {
            assert.equal((await fundMe.dataFeed()), "0x694AA1769357215DE4FAC081bf1f309aDC325306")
        }
    })

    // fund, getFund, refund

    // unit test for fund
    // window closed, value greater than minimum, fund failed.
    it("window closed, value greater than minimum, fund failed.", async function () {
        // Increase time by 181 seconds (3min 1sec)
        await helpers.time.increase(181)
        
        // Mine a new block to confirm time change
        await helpers.mine()

        // Corrected assertion syntax with await and proper chaining
        await expect(
            fundMe.fund({value: ethers.parseEther("0.01")})
        ).to.be.revertedWith("window is closed")
    })

    it("window open, value is less than minimum, fund failed",
        async function () {
            await expect(
                fundMe.fund({value: ethers.parseEther("0.0001")})
            ).to.be.revertedWith("send more ETH")
        }
    )

    it("window open, value is greater minimum, fund success",
        async function () {
            await fundMe.fund({value: ethers.parseEther("0.01")})
            const balance = await fundMe.fundersToAmount(firstAccount)
            expect(balance).to.equal(ethers.parseEther("0.01"))
        }
    )

    it("ont owner, window closed, target reached, getFund failed",
        async function () {
            await fundMe.fund({value: ethers.parseEther("1")})
            await helpers.time.increase(200)
            await helpers.mine()
            await expect(fundMeSecondAccount.getFund()).to.be.revertedWith("Only the contract owner can do this")
        }
    )

    it("window open, target reache, getFund failed", 
        async function () {
            await fundMe.fund({value: ethers.parseEther("1")})
            await expect(fundMe.getFund()).to.be.revertedWith("window is not closed")
        }
    )

    it("window closed, target not reached, getFund failed",
        async function () {
            await fundMe.fund({value: ethers.parseEther("0.001")})
            await helpers.time.increase(200)
            await helpers.mine()
            await expect(fundMe.getFund()).to.be.revertedWith("The fund is not ready yet.")
        }
    )

    it("window chosed, target reached, getFund success",
        async function () {
            await fundMe.fund({value: ethers.parseEther("1")})
            await helpers.time.increase(200)
            await helpers.mine()
            await expect(fundMe.getFund()).to.emit(fundMe, "FundWithdrawByOwner").withArgs(ethers.parseEther("1"))
        }
    )

    it("window open, target  reached, funder has balence", 
        async function () {
            await fundMe.fund({value: ethers.parseEther("0.1")})
            await expect(fundMe.refund()).to.be.revertedWith("window is not closed")
        }
    )

    it("window close, target reached, funder has balence", 
        async function () {
            await fundMe.fund({value: ethers.parseEther("1")})
            await helpers.time.increase(200)
            await helpers.mine()
            await expect(fundMe.refund()).to.be.revertedWith("The fund is not ready yet.")
        }
    )

    it("window close, target not reached, funder has balence", 
        async function () {
            await fundMe.fund({value: ethers.parseEther("0.001")})
            await helpers.time.increase(200)
            await helpers.mine()
            await expect(fundMeSecondAccount.refund()).to.be.revertedWith("You can't refund if you haven't donated.")
        }
    )

    it("window close, target not reached, funder has balence", 
        async function () {
            await fundMe.fund({value: ethers.parseEther("0.001")})
            await helpers.time.increase(200)
            await helpers.mine()
            await expect(fundMe.refund()).to.emit(fundMe, "RefundByFunder").withArgs(firstAccount, ethers.parseEther("0.001"))
        }
    )
})
```

# 集成测试
 在测试网上进行测试，过程为真实时间。
``` js
const { ethers, deployments, getNamedAccounts, network } = require("hardhat")
const { assert, expect } = require("chai")
const helpers = require("@nomicfoundation/hardhat-network-helpers")

const { developmentChains } = require("../../helper-hardhat-config")

developmentChains.includes(network.name)
? describe.skip
:describe("test fundme contract", async function() {
    let fundMe
    let firstAccount
    let secondAccount
    let mockV3Aggregator
    let fundMeSecondAccount
    this.beforeEach(async function() {
        await deployments.fixture(["all"])
        firstAccount = (await getNamedAccounts()).firstAccount
        secondAccount = (await getNamedAccounts()).secondAccount

        const fundMeDeployment = await deployments.get("FundMe")
        mockV3Aggregator = await deployments.get("MockV3Aggregator")
        fundMe = await ethers.getContractAt("FundMe", fundMeDeployment.address)
        fundMeSecondAccount = await ethers.getContract("FundMe", secondAccount)
    })

    it("fund and getFund successfully",
        async function () {
        await fundMe.fund({value: ethers.parseEther("0.5")})
        await new Promise(resolve => setTimeout(181*1000))
        const getFundTx = await fundMe.getFund()
        const getFundReceipt = getFundTx.wait()
        expect(getFundReceipt).to.emit(fundMe, "FundWithdrawByOwner")
            .withArgs(ethers.parseEther("0.5"))
    })

    it("fund and refund successfully",
        async function () {
        await fundMe.fund({value: ethers.parseEther("0.001")})
        await new Promise(resolve => setTimeout(181*1000))
        const refundTx = await fundMe.getFund()
        const refundReceipt = refundTx.wait()
        expect(refundReceipt).to.emit(fundMe, "RefundByFunder")
            .withArgs(firstAccount, ethers.parseEther("0.001"))
    })

})
```

# 小工具
* npm install --save-dev hardhat-gas-report
```js
  gasReporter: {
    enabled: true
  }
```

```
·------------------------|----------------------------|-------------|-----------------------------·
|  Solc version: 0.8.28  ·  Optimizer enabled: false  ·  Runs: 200  ·  Block limit: 30000000 gas  │
·························|····························|·············|······························
|  Methods                                                                                        │
·············|···········|··············|·············|·············|···············|··············
|  Contract  ·  Method   ·  Min         ·  Max        ·  Avg        ·  # calls      ·  usd (avg)  │
·············|···········|··············|·············|·············|···············|··············
|  FundMe    ·  fund     ·           -  ·          -  ·      64500  ·            9  ·          -  │
·············|···········|··············|·············|·············|···············|··············
|  FundMe    ·  getFund  ·           -  ·          -  ·      74821  ·            2  ·          -  │
·············|···········|··············|·············|·············|···············|··············
|  FundMe    ·  refund   ·           -  ·          -  ·      51354  ·            2  ·          -  │
·············|···········|··············|·············|·············|···············|··············
|  Deployments           ·                                          ·  % of limit   ·             │
·························|··············|·············|·············|···············|··············
|  FundMe                ·           -  ·          -  ·    1417324  ·        4.7 %  ·          -  │
·························|··············|·············|·············|···············|··············
|  MockV3Aggregator      ·           -  ·          -  ·     694833  ·        2.3 %  ·          -  │
·------------------------|--------------|-------------|-------------|---------------|-------------·
```

代码覆盖工具

*  npx hardhat coverage 
