# Hi, I'm Raghav

I'm a second-year Information and Communication Technology student at KTH Royal Institute of Technology in Stockholm. Born in India and raised in South Africa, I moved to Sweden for university.

Software engineering, AI and finance interest me most. The stock market is what got me into programming: before university I learned Python and built a bot that traded on India's stock exchange by itself. At KTH I've gone deeper, from data structures in C to databases and C code running on a RISC-V processor with no operating system. I also like to check with real measurements that things work the way the theory says.

I'm looking for a summer 2027 internship in any of those three areas. Feel free to get in touch: [raghavv@kth.se](mailto:raghavv@kth.se)

## Some of the things I've built

### [NSE Swing-Trading Bot](https://github.com/raghav-vjay/nse-swing-trading-bot)
My first real project, built in autumn 2023 before university. A Python bot that runs a swing-trading strategy on its own: it logs in to a Zerodha account (including the two-factor code), scans the National Stock Exchange for an RSI momentum setup, places the buy, and protects every trade with a stop-loss and profit target. It traded with real money, and its README covers what I'd change if I built it again today.

<img src="images/trading-bot-strategy.png" width="620" alt="Illustration of the bot's entry, stop-loss and target rules">

`Python` · `Kite Connect API` · `pandas` · `Selenium` · `TOTP 2FA` · `automation`

### [RISC-V Image Processing](https://github.com/raghav-vjay/riscv-image-processing)
Image filters written in C that run directly on a RISC-V processor on an FPGA board, with no operating system. You pick filters with the board's switches and can chain as many as you like, and the board reports its clock cycles and cache misses for each one.

<p>
  <img src="images/riscv-board.jpg" height="210" alt="Emboss filter output from the board next to the original photo">
  <img src="images/riscv-filters.jpg" height="210" alt="All 12 filters applied to a test image">
</p>

`C` · `RISC-V` · `bare metal` · `memory-mapped I/O` · `performance counters` · built with [@Ighorreis97](https://github.com/Ighorreis97)

### [Teaching-Load Planning Database](https://github.com/raghav-vjay/teaching-load-database)
A PostgreSQL database for planning university courses and sharing out teaching hours, built in a team of three. Triggers stop any teacher from getting more than four courses in a period and keep exam and admin hours up to date, and the SQL reports were tuned on 1.3 million generated rows. A Java program on top uses JDBC to work out teaching costs and allocate teachers, with transactions and row locking.

<img src="images/teaching-load-er.png" width="620" alt="ER diagram of the teaching-load database">

`PostgreSQL` · `PL/pgSQL` · `Java` · `JDBC` · `transactions` · `query optimisation` · built with [@Ighorreis97](https://github.com/Ighorreis97)

### [Algorithms & Data Structures in C](https://github.com/raghav-vjay/c-algorithms-benchmarks)
Thirteen data structures and algorithms written from scratch and benchmarked to check the theory against real measurements. The last one is a route planner for the European rail network. With Dijkstra's algorithm it finds the shortest path from Malmö to Kiruna about 25,000× faster than my first depth-first search did.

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

## Tools I use

- **Languages:** C · Python · Java · SQL · RISC-V assembly
- **Databases:** PostgreSQL · PL/pgSQL · JDBC
- **Tools:** Linux · GCC · LaTeX · Logisim · QUCS · oscilloscopes

## A bit more about me

- Finished school in South Africa as Dux Scholar. Earlier, in Grade 10, I had the top IGCSE ICT result in the country, and I received the Exceptional Achievement Award for a 100% average in AS Mathematics in school exams.
- Interested in markets since school: two years in the JSE Investment Challenge, alongside the [trading bot](https://github.com/raghav-vjay/nse-swing-trading-bot).
- Volunteered as a maths and physics tutor at a children's home and a community centre near Johannesburg every Friday in 2023 and 2024 (100+ hours).
- Duke of Edinburgh's / President's Award (Bronze).
