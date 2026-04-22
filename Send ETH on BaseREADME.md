import { ethers } from "ethers";

const RPC = "https://mainnet.base.org";

const PRIVATE_KEY = "YOUR_PRIVATE_KEY";
const TO = "0xReceiverAddress";

async function main() {
  const provider = new ethers.JsonRpcProvider(RPC);
  const wallet = new ethers.Wallet(PRIVATE_KEY, provider);

  const tx = await wallet.sendTransaction({
    to: TO,
    value: ethers.parseEther("0.001"),
  });

  console.log("Transaction sent:", tx.hash);
}

main();
