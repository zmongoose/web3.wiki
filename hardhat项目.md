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

分别设置SEPOLIA_URL, SEPOLIA_KEY

