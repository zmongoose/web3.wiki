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

```
在 Hardhat 开发环境中，hre（Hardhat Runtime Environment）是一个包含了 Hardhat 所有功能和配置的对象。getNamedAccounts 和 deployments 是 hre 中非常实用的工具，getNamedAccounts 用于获取在配置文件中定义的命名账户，deployments 用于管理合约的部署过程。以下是它们的使用示例：
1. 项目初始化与依赖安装
首先，创建一个新的 Hardhat 项目并安装必要的依赖：
bash
mkdir hardhat-deploy-example
cd hardhat-deploy-example
npm init -y
npm install --save-dev hardhat @nomicfoundation/hardhat-toolbox hardhat-deploy
npx hardhat
在初始化 Hardhat 项目时，选择创建一个基本的项目模板。
2. 配置命名账户
在 hardhat.config.js 文件中配置命名账户：
javascript
require("@nomicfoundation/hardhat-toolbox");
require("hardhat-deploy");

/** @type import('hardhat/config').HardhatUserConfig */
module.exports = {
    solidity: "0.8.18",
    namedAccounts: {
        deployer: 0, // 第一个账户作为部署者
        user: 1 // 第二个账户作为用户
    },
    networks: {
        hardhat: {
            chainId: 31337
        }
    }
};
上述配置中，我们定义了两个命名账户：deployer 和 user，分别对应 Hardhat 本地网络中的第一个和第二个账户。
3. 编写智能合约
在 contracts 目录下创建一个名为 SimpleStorage.sol 的智能合约：
solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract SimpleStorage {
    uint256 private storedValue;

    function setValue(uint256 _value) public {
        storedValue = _value;
    }

    function getValue() public view returns (uint256) {
        return storedValue;
    }
}
这个合约包含一个状态变量 storedValue，以及两个方法：setValue 用于设置变量的值，getValue 用于获取变量的值。
4. 编写部署脚本
在 deploy 目录下创建一个名为 01_deploy_simple_storage.js 的部署脚本：
javascript
module.exports = async ({ getNamedAccounts, deployments }) => {
    const { deploy } = deployments;
    const { deployer } = await getNamedAccounts();

    // 部署合约
    const simpleStorage = await deploy("SimpleStorage", {
        from: deployer,
        args: [],
        log: true
    });

    console.log("SimpleStorage 合约地址:", simpleStorage.address);
};

module.exports.tags = ["SimpleStorage"];
代码解释
getNamedAccounts：用于获取在 hardhat.config.js 中定义的命名账户。
deployments：包含了部署相关的方法，如 deploy 用于部署合约。
deploy 方法：用于部署合约，参数包括合约名称、部署者地址、构造函数参数等。
5. 编写交互脚本
在 scripts 目录下创建一个名为 interact.js 的脚本，用于与部署的合约进行交互：
javascript
async function main() {
    const { getNamedAccounts, deployments } = require("hardhat");
    const { deployer, user } = await getNamedAccounts();

    // 获取部署的合约实例
    const simpleStorageDeployment = await deployments.get("SimpleStorage");
    const SimpleStorage = await ethers.getContractFactory("SimpleStorage");
    const simpleStorage = SimpleStorage.attach(simpleStorageDeployment.address);

    // 使用部署者账户设置值
    const setTx = await simpleStorage.connect(await ethers.getSigner(deployer)).setValue(42);
    await setTx.wait();

    // 使用用户账户获取值
    const value = await simpleStorage.connect(await ethers.getSigner(user)).getValue();
    console.log("合约中存储的值:", value.toString());
}

main()
    .then(() => process.exit(0))
    .catch((error) => {
        console.error(error);
        process.exit(1);
    });
代码解释
getNamedAccounts：获取命名账户。
deployments.get：根据合约名称获取部署信息，包括合约地址。
ethers.getContractFactory 和 attach：用于创建合约实例。
connect：用于指定使用哪个账户与合约进行交互。
6. 启动 Hardhat 本地网络并运行脚本
在终端中启动 Hardhat 本地网络：
bash
npx hardhat node
在另一个终端窗口中运行部署脚本：
bash
npx hardhat run deploy/01_deploy_simple_storage.js --network localhost

运行交互脚本：
bash
npx hardhat run scripts/interact.js --network localhost

通过以上步骤，你可以看到 getNamedAccounts 和 deployments 的使用效果，包括获取命名账户、部署合约以及与合约进行交互。
```
