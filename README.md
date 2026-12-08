# Hi, I'm Raghav 👋

I'm a second-year **Information and Communication Technology** student at **KTH Royal Institute of Technology** in Stockholm. I was born in India, grew up in South Africa and moved to Sweden for university.

I'm most interested in software engineering, AI and finance, and I enjoy using technology to solve real problems. I got into programming through the stock market: before university I self-studied Python and built a bot that fully automated a trading strategy on India's stock exchange. At KTH I've gone deeper, from data structures in C to databases and C code running on a RISC-V processor with no operating system. I also like to check with real measurements that things work the way the theory says.

**I'm looking for a summer 2027 internship** in software engineering, AI or finance. Feel free to get in touch: [raghavv@kth.se](mailto:raghavv@kth.se)

---

## Some of the things I've built

### [NSE Swing-Trading Bot](https://github.com/raghav-vjay/nse-swing-trading-bot)
My first real project, built in 2023–2024 before university. A Python bot that fully automates a swing-trading strategy: it logs in to a Zerodha account (including the two-factor code), scans the National Stock Exchange for an RSI momentum setup, places the buy, and protects every trade with a stop-loss and profit target. It traded real money. The README also covers what I'd change if I built it again today.

<img src="images/trading-bot-strategy.png" width="620" alt="Illustration of the bot's entry, stop-loss and target rules">

`Python` · `Kite Connect API` · `pandas` · `Selenium` · `TOTP 2FA` · `automation`

### [RISC-V Image Processing](https://github.com/raghav-vjay/riscv-image-processing)
Image filters written in C that run directly on a RISC-V processor on an FPGA board, with no operating system. You pick filters with the board's switches and can chain as many as you like, and the board reports its clock cycles and cache misses for each one.

<p>
  <img src="images/riscv-board.jpg" height="210" alt="Emboss filter output from the board next to the original photo">
  <img src="images/riscv-filters.jpg" height="210" alt="All 12 filters applied to a test image">
</p>

`C` · `RISC-V` · `bare metal` · `memory-mapped I/O` · `performance counters` · built with [@Ighorreis97](https://github.com/Ighorreis97)

### [Algorithms & Data Structures in C](https://github.com/raghav-vjay/c-algorithms-benchmarks)
Thirteen data structures and algorithms written from scratch and benchmarked to check the theory against real measurements. It ends with a route planner that finds the shortest path between two cities on the European rail network, where Dijkstra's algorithm finds Malmö → Kiruna about **25,000× faster** than my first depth-first search.

<img src="images/benchmarks.png" width="720" alt="Benchmark charts for search, sorting and shortest path">

`C` · `benchmarking` · `hash tables` · `heaps` · `graphs` · `Dijkstra`

### [Electronics Labs](https://github.com/raghav-vjay/electronics-labs)
Seven hardware labs: logic gates built from single transistors, a finite state machine, a counter driving a 7-segment display, and analog filters. For each one I did the calculations, simulated it, built it and measured it.

<p>
  <img src="images/seven-segment.jpg" height="200" alt="Counter driving a 7-segment display">
  <img src="images/square-to-sine.png" height="200" alt="A band-pass filter turning a square wave into a sine wave">
</p>

`digital logic` · `CMOS` · `Logisim` · `QUCS` · `oscilloscope`

### [Java OOP Fundamentals](https://github.com/raghav-vjay/java-oop-fundamentals)
Abstract data types with interchangeable array and linked implementations, a file-backed thesaurus, and a before-and-after refactoring exercise.

`Java` · `interfaces` · `file I/O` · `exceptions`

### Coming soon
- **Teaching-load planning database**: a PostgreSQL database for planning university courses and teaching hours, which I'm building in a team of three. It will be public once the course is finished.

---

## Tools I use

- **Languages:** C · Python · Java · SQL · RISC-V assembly
- **Databases:** PostgreSQL · PL/pgSQL
- **Tools:** Linux · GCC · LaTeX · Logisim · QUCS · oscilloscopes

## A bit more about me

- Finished school in South Africa as **Dux Scholar**. Earlier, in Grade 10, I had the **top IGCSE ICT result in the country**, and I received the Exceptional Achievement Award for a 100% average in AS Mathematics.
- Interested in markets since school: two years in the **JSE Investment Challenge**, alongside the [trading bot](https://github.com/raghav-vjay/nse-swing-trading-bot).
- Volunteered as a **maths and physics tutor** at a children's home and a community centre near Johannesburg (50+ hours), using analogies and group problem-solving to rebuild students' fundamentals.
- **Duke of Edinburgh's / President's Award** (Bronze).

**Reach me:** [raghavv@kth.se](mailto:raghavv@kth.se)
