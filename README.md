# Hi, I'm Raghav 👋

I'm a second-year **Information and Communication Technology** student at **KTH Royal Institute of Technology** in Stockholm. I was born in India, grew up in South Africa and moved to Sweden for university.

I'm most interested in software engineering, AI and finance. I got into programming through the stock market: as a teenager I taught myself Python and built a bot that traded on India's stock exchange. At KTH I've gone further down the stack, from data structures in C to databases and bare-metal code on a RISC-V processor, and I like checking with real measurements that things work the way the theory says.

**I'm looking for a summer 2027 internship** in software engineering, AI or finance. If you're working on something like that, I'd love to hear from you: [raghavv@kth.se](mailto:raghavv@kth.se)

---

## Some of the things I've built

### [NSE Swing-Trading Bot](https://github.com/raghav-vjay/nse-swing-trading-bot)
My first real project, built when I was 16–17. A Python bot that logs in to a Zerodha account by itself (including the two-factor code), scans the National Stock Exchange for an RSI momentum setup, places the buy, and protects every trade with an automatic stop-loss and profit target. It traded real money. The README also covers what I'd change if I built it again today.

<img src="images/trading-bot-strategy.png" width="620" alt="Illustration of the bot's entry, stop-loss and target rules">

`Python` · `Kite Connect API` · `pandas` · `Selenium` · `TOTP 2FA` · `automation`

### [RISC-V Image Processing](https://github.com/raghav-vjay/riscv-image-processing)
Photo filters running directly on a RISC-V soft-core CPU on an FPGA board, written in bare-metal C. Pick filters with the board's switches, chain as many as you like, and the board reports its own clock cycles and cache misses for every one.

<p>
  <img src="images/riscv-board.jpg" height="210" alt="Emboss filter output from the board next to the original photo">
  <img src="images/riscv-filters.jpg" height="210" alt="All 12 filters applied to a test image">
</p>

`C` · `RISC-V` · `bare metal` · `memory-mapped I/O` · `performance counters` · built with [@Ighorreis97](https://github.com/Ighorreis97)

### [Algorithms & Data Structures in C](https://github.com/raghav-vjay/c-algorithms-benchmarks)
Thirteen data structures and algorithms written from scratch and benchmarked to check the theory against reality. It ends with a train route planner where Dijkstra finds Malmö → Kiruna about **25,000× faster** than my first brute-force attempt.

<img src="images/benchmarks.png" width="720" alt="Benchmark charts for search, sorting and shortest path">

`C` · `benchmarking` · `hash tables` · `heaps` · `graphs` · `Dijkstra`

### [Electronics Labs](https://github.com/raghav-vjay/electronics-labs)
Seven hardware labs: logic built from single transistors, a finite state machine, a counter driving a 7-segment display, and analog filters, each one calculated, simulated, built and measured.

<p>
  <img src="images/seven-segment.jpg" height="200" alt="Counter driving a 7-segment display">
  <img src="images/square-to-sine.png" height="200" alt="A band-pass filter turning a square wave into a sine wave">
</p>

`digital logic` · `CMOS` · `Logisim` · `QUCS` · `oscilloscope`

### [Java OOP Fundamentals](https://github.com/raghav-vjay/java-oop-fundamentals)
Abstract data types with interchangeable array and linked implementations, a file-backed thesaurus, and a before-and-after refactoring exercise.

`Java` · `interfaces` · `file I/O` · `exceptions`

### Coming soon
- **Teaching-load planning database**: a PostgreSQL schema with a workload-limiting trigger and tuned analytical SQL, built in a team of three. Public once it's been graded.

---

## Tools I use

- **Languages:** C · Java · Python · SQL (PostgreSQL, PL/pgSQL) · RISC-V assembly · LaTeX
- **Tools:** Git · Linux · GCC · Make · Logisim · QUCS · oscilloscopes and lab instruments

## A bit more about me

- Finished school in South Africa as **Dux Scholar**. Earlier, in Grade 10, I had the **top IGCSE ICT result in the country**, and I kept a 100% average in AS Mathematics in my final year.
- Into markets since school: two years in the **JSE Investment Challenge**, alongside the [trading bot](https://github.com/raghav-vjay/nse-swing-trading-bot).
- Volunteered as a **maths and physics tutor** at a children's home and a community centre near Johannesburg (50+ hours).
- **Duke of Edinburgh's / President's Award** (Bronze).

**Reach me:** [raghavv@kth.se](mailto:raghavv@kth.se)
