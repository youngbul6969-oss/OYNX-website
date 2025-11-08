// OynxLanding.jsx
import React from "react";
import { motion } from "framer-motion";

/*
  - Requires: Tailwind CSS + framer-motion
  - Install: npm install framer-motion
  - Tailwind: follow Tailwind setup for CRA/Next.js
  - Replace placeholders:
      - CONTRACT_ADDRESS
      - LINKS (twitter, discord, dex link)
      - Email/contact
*/

export default function OynxLanding() {
  const CONTRACT_ADDRESS = "0xYOUR_CONTRACT_ADDRESS_HERE";
  const BUY_LINK = "https://app.uniswap.org/#/swap?outputCurrency=0xYOUR_CONTRACT_ADDRESS_HERE";
  const TWITTER = "https://twitter.com/oynxcoin";
  const DISCORD = "https://discord.gg/placeholder";

  return (
    <div className="min-h-screen bg-gradient-to-b from-black via-gray-900 to-black text-white antialiased">
      <header className="max-w-6xl mx-auto px-6 py-6 flex items-center justify-between">
        <div className="flex items-center gap-4">
          <div className="w-12 h-12 rounded-full bg-gradient-to-br from-yellow-400 via-amber-500 to-rose-500 flex items-center justify-center shadow-2xl">
            <span className="font-extrabold text-black">OY</span>
          </div>
          <div>
            <div className="text-xl font-bold tracking-tight">Oynx</div>
            <div className="text-sm text-gray-300">Memecoin • Community-First</div>
          </div>
        </div>

        <nav className="hidden md:flex items-center gap-6 text-sm text-gray-300">
          <a href="#tokenomics" className="hover:text-white">Tokenomics</a>
          <a href="#roadmap" className="hover:text-white">Roadmap</a>
          <a href="#howto" className="hover:text-white">How to Buy</a>
          <a href={BUY_LINK} target="_blank" rel="noreferrer" className="bg-gradient-to-r from-amber-400 to-rose-400 text-black px-4 py-2 rounded-lg font-semibold">Buy OYNX</a>
        </nav>

        <div className="md:hidden">
          <a href={BUY_LINK} target="_blank" rel="noreferrer" className="bg-amber-400 text-black px-3 py-2 rounded-md font-semibold">Buy</a>
        </div>
      </header>

      {/* HERO */}
      <section className="max-w-6xl mx-auto px-6 py-20 md:py-32 flex flex-col md:flex-row items-center gap-12">
        <motion.div
          initial={{ opacity: 0, x: -18 }}
          animate={{ opacity: 1, x: 0 }}
          transition={{ duration: 0.6 }}
          className="flex-1"
        >
          <h1 className="text-5xl md:text-6xl font-extrabold tracking-tight leading-tight">
            <span className="bg-clip-text text-transparent bg-gradient-to-r from-amber-300 via-pink-300 to-indigo-400">
              Oynx
            </span>
            <span className="block text-white text-3xl md:text-4xl mt-2 font-medium">The Memecoin With Momentum</span>
          </h1>

          <p className="mt-6 text-gray-300 max-w-2xl">
            Join the Oynx community — where hype, utility, and culture collide.
            Fair launch. Community-first tokenomics. Liquidity locked. Built to meme, engineered to shine.
          </p>

          <div className="mt-8 flex gap-3">
            <a href={BUY_LINK} target="_blank" rel="noreferrer" className="px-6 py-3 rounded-full bg-gradient-to-r from-amber-400 to-rose-500 text-black font-bold shadow-lg hover:scale-105 transform transition">
              Buy OYNX
            </a>
            <a href="#tokenomics" className="px-5 py-3 rounded-full border border-gray-700 text-gray-200 hover:border-amber-400">Tokenomics</a>
          </div>

          <div className="mt-8 flex gap-4 text-sm text-gray-300">
            <div className="bg-gray-800/40 rounded-lg px-4 py-2">
              <div className="text-xs">Market</div>
              <div className="font-semibold text-white">Memecoin / Community</div>
            </div>
            <div className="bg-gray-800/40 rounded-lg px-4 py-2">
              <div className="text-xs">Launch</div>
              <div className="font-semibold text-white">Fair Launch • Liquidity Locked</div>
            </div>
            <div className="bg-gray-800/40 rounded-lg px-4 py-2">
              <div className="text-xs">Contract</div>
              <div className="font-semibold text-white truncate max-w-xs">{CONTRACT_ADDRESS}</div>
            </div>
          </div>
        </motion.div>

        <motion.div
          initial={{ opacity: 0, scale: 0.96 }}
          animate={{ opacity: 1, scale: 1 }}
          transition={{ duration: 0.6 }}
          className="flex-1 w-full max-w-lg"
        >
          <div className="rounded-3xl p-6 bg-gradient-to-br from-white/3 to-white/5 border border-white/5 shadow-2xl">
            <GlowCoin />
            <div className="mt-4 text-center">
              <div className="text-2xl font-bold">OYNX</div>
              <div className="text-gray-300 text-sm">Supply: 1,000,000,000</div>
              <div className="mt-4 flex justify-center gap-3">
                <a href={BUY_LINK} target="_blank" rel="noreferrer" className="px-4 py-2 bg-amber-400 rounded-full font-semibold text-black">Buy Now</a>
                <a href={DISCORD} target="_blank" rel="noreferrer" className="px-4 py-2 border border-gray-700 rounded-full text-gray-200">Join Discord</a>
              </div>
            </div>
          </div>
        </motion.div>
      </section>

      {/* TOKENOMICS */}
      <section id="tokenomics" className="max-w-6xl mx-auto px-6 py-16 border-t border-gray-800">
        <h2 className="text-3xl font-bold">Tokenomics</h2>
        <p className="text-gray-400 mt-2 max-w-2xl">Transparent supply, fair distribution, community-first reserve and liquidity lock.</p>

        <div className="mt-8 grid md:grid-cols-2 gap-8">
          <div className="rounded-2xl p-6 bg-gradient-to-br from-gray-900 to-black border border-gray-800">
            <div className="text-sm text-gray-400">Total Supply</div>
            <div className="text-3xl font-bold mt-2">1,000,000,000 OYNX</div>

            <div className="mt-6">
              <div className="flex items-center justify-between py-2 border-b border-gray-800">
                <div className="text-gray-300">Liquidity</div>
                <div className="font-semibold">40%</div>
              </div>
              <div className="flex items-center justify-between py-2 border-b border-gray-800">
                <div className="text-gray-300">Ecosystem & Rewards</div>
                <div className="font-semibold">25%</div>
              </div>
              <div className="flex items-center justify-between py-2 border-b border-gray-800">
                <div className="text-gray-300">Team (Vested)</div>
                <div className="font-semibold">10%</div>
              </div>
              <div className="flex items-center justify-between py-2 border-b border-gray-800">
                <div className="text-gray-300">Marketing & Partnerships</div>
                <div className="font-semibold">15%</div>
              </div>
              <div className="flex items-center justify-between py-2">
                <div className="text-gray-300">Reserve</div>
                <div className="font-semibold">10%</div>
              </div>
            </div>
          </div>

          <div className="rounded-2xl p-6 bg-gradient-to-br from-gray-900 to-black border border-gray-800">
            <div className="text-sm text-gray-400">Why this split?</div>
            <ul className="mt-4 text-gray-300 list-disc pl-5 space-y-3">
              <li><strong>Liquidity:</strong> Ensures healthy markets and low slippage.</li>
              <li><strong>Ecosystem:</strong> Rewards, airdrops, and community programs.</li>
              <li><strong>Vested Team:</strong> Long-term alignment (vesting schedule visible on-chain).</li>
              <li><strong>Marketing:</strong> Meme campaigns, influencer drops, and AMAs.</li>
            </ul>
          </div>
        </div>

        <div className="mt-8">
          <TokenomicsChart />
        </div>
      </section>

      {/* ROADMAP */}
      <section id="roadmap" className="max-w-6xl mx-auto px-6 py-16 border-t border-gray-800">
        <h2 className="text-3xl font-bold">Roadmap</h2>
        <p className="text-gray-400 mt-2">From launch to community-driven utility.</p>

        <div className="mt-8 grid md:grid-cols-3 gap-6">
          <RoadmapCard quarter="Q1 • Launch" items={[
            "Fair launch & liquidity lock",
            "Website + docs",
            "Initial community airdrop"
          ]} />
          <RoadmapCard quarter="Q2 • Growth" items={[
            "Major exchange listings",
            "Influencer drops & viral campaigns",
            "Community grants program"
          ]} />
          <RoadmapCard quarter="Q3 • Utility" items={[
            "Staking rewards beta",
            "NFT collabs & merch",
            "DAO governance v0"
          ]} />
        </div>
      </section>

      {/* HOW TO BUY */}
      <section id="howto" className="max-w-6xl mx-auto px-6 py-16 border-t border-gray-800">
        <h2 className="text-3xl font-bold">How to Buy OYNX</h2>
        <p className="text-gray-400 mt-2 max-w-2xl">Simple steps for new crypto users. Do not use funds you cannot afford to lose.</p>

        <div className="mt-6 grid md:grid-cols-3 gap-6">
          <div className="rounded-2xl p-6 bg-gray-900 border border-gray-800">
            <div className="text-sm text-gray-400">Step 1</div>
            <div className="font-semibold mt-2">Get a Wallet</div>
            <div className="text-gray-300 mt-3">Install MetaMask or a mobile wallet. Secure your seed phrase offline.</div>
          </div>

          <div className="rounded-2xl p-6 bg-gray-900 border border-gray-800">
            <div className="text-sm text-gray-400">Step 2</div>
            <div className="font-semibold mt-2">Buy ETH</div>
            <div className="text-gray-300 mt-3">Buy ETH on an exchange (Coinbase, Binance) and send to your wallet.</div>
          </div>

          <div className="rounded-2xl p-6 bg-gray-900 border border-gray-800">
            <div className="text-sm text-gray-400">Step 3</div>
            <div className="font-semibold mt-2">Swap for OYNX</div>
            <div className="text-gray-300 mt-3">Open the swap link and swap ETH for OYNX. Set slippage to 1-3% (adjust as needed).</div>
            <a href={BUY_LINK} target="_blank" rel="noreferrer" className="mt-4 inline-block px-4 py-2 bg-amber-400 rounded-full text-black font-semibold">Open Swap</a>
          </div>
        </div>

        <div className="mt-6 bg-gradient-to-br from-black/40 to-white/3 rounded-lg p-4 border border-gray-800">
          <div className="text-sm text-gray-300 font-semibold">Security Tips</div>
          <ul className="list-disc pl-5 mt-2 text-gray-400">
            <li>Double-check contract address before swapping.</li>
            <li>Beware of phishing domains and fake tokens.</li>
            <li>Never share your seed phrase.</li>
          </ul>
        </div>

        <div className="mt-6 p-4 rounded-lg border border-rose-600 bg-rose-900/10 text-rose-300">
          <strong>Risk Disclosure — Not Financial Advice:</strong> Crypto assets are extremely volatile. This page is promotional and for entertainment/educational purposes only. Do your own research (DYOR). Do not invest more than you can afford to lose.
        </div>
      </section>

      {/* SOCIALS */}
      <section className="max-w-6xl mx-auto px-6 py-12 border-t border-gray-800">
        <div className="flex items-center justify-between">
          <div>
            <h3 className="text-2xl font-bold">Join the Pack</h3>
            <p className="text-gray-400 mt-2">Follow Oynx for drops, airdrops, and community events.</p>
          </div>

          <div className="flex gap-4">
            <a href={TWITTER} target="_blank" rel="noreferrer" className="px-4 py-3 bg-gradient-to-r from-amber-400 to-pink-400 rounded-full text-black font-semibold shadow">Twitter</a>
            <a href={DISCORD} target="_blank" rel="noreferrer" className="px-4 py-3 border border-gray-700 rounded-full text-gray-200">Discord</a>
          </div>
        </div>
      </section>

      {/* FOOTER */}
      <footer className="border-t border-gray-800 mt-8">
        <div className="max-w-6xl mx-auto px-6 py-6 flex flex-col md:flex-row items-center justify-between text-sm text-gray-500">
          <div>© {new Date().getFullYear()} Oynx • Not financial advice • DYOR</div>
          <div className="flex items-center gap-4 mt-3 md:mt-0">
            <a href="#" className="hover:text-white">Privacy</a>
            <a href="#" className="hover:text-white">Terms</a>
          </div>
        </div>
      </footer>
    </div>
  );
}

/* ---------- small presentational subcomponents ---------- */

function GlowCoin() {
  return (
    <div className="relative flex items-center justify-center">
      <div className="w-40 h-40 rounded-full bg-gradient-to-tr from-amber-400 to-pink-400 flex items-center justify-center shadow-2xl transform rotate-6">
        <div className="w-28 h-28 rounded-full bg-black/60 border border-white/5 flex items-center justify-center text-3xl font-extrabold text-white">OYNX</div>
      </div>
      {/* subtle animated rings */}
      <div className="absolute w-52 h-52 rounded-full border border-amber-400/20 animate-pulse-slow" />
    </div>
  );
}

function TokenomicsChart() {
  // simple visual placeholder: a radial-like bar set done with CSS
  return (
    <div className="mt-6 flex items-center justify-center">
      <div className="w-56 h-56 rounded-full bg-gradient-to-br from-amber-300/10 to-pink-300/5 border border-gray-800 flex items-center justify-center">
        <div className="text-center">
          <div className="text-2xl font-bold">40%</div>
          <div className="text-sm text-gray-300">Liquidity</div>
        </div>
      </div>
    </div>
  );
}

function RoadmapCard({ quarter, items = [] }) {
  return (
    <motion.div whileHover={{ y: -6 }} className="rounded-2xl p-6 bg-gradient-to-br from-gray-900 to-black border border-gray-800">
      <div className="text-sm text-amber-300 font-semibold">{quarter}</div>
      <ul className="mt-4 list-disc pl-5 space-y-2 text-gray-300">
        {items.map((it, i) => <li key={i}>{it}</li>)}
      </ul>
    </motion.div>
  );
}
