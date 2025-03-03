# Outline

*A retrospective on 20 years of software development lessons*



## Introduction

- Quick intro of Sander & Eduard, career highlights, and how our perspectives differ.
- What this session is about
- This is about **our** experiences and what works best **for us**



## Setting the scene

- VotR app
- It has some problems...
- "Some of these problems are familiar to all of us—let’s explore and fix them together."



## Lessons learned (30 min?)

Each section includes:

​	1.	**Brief setup** – What problem are we tackling?

​	2.	**Audience vote** – Get input on which trade-off resonates with them.

​	3.	**Live coding fix** – Show a common mistake and how we’d improve it.

​	4.	**Trade-off table** – Summarize the different options and their pros/cons.



0. Zorg voor een goede dev omgeving/experience

1. Microservices/(modular) monolith

   1. Reden voor microservices bij VotR is omdat we verschillende uitwerkingen (wel/geen feature slicing) willen kunnen tonen.

2. Dependencies / inzet nieuwe technieken
   1. .NET Aspire
   2. SnakeCaseNaming example: doe iets zelfs ipv convenience library dependency

3. SOLID abstractie [Eduard]

   - dogma -> principles

   - Single Responsibility
     - Niet te groot; meer een vuistregel
     - Transaction script leest juist lekkerder in een handler? (private methods zouden toch niet hergebruikt worden)


      - DRY -> is het echt hetzelfde? Treedt ook op bij abstractie/inheritance
        - Credit Card / Debit Card (zoek domain voorbeeld)

4. Code met hoge functionele cohesie bij elkaar -> belangrijker dan technische lagen [Sander] - pas VoteService aan

   1. Laat verschillende oplossingen zien: SurveysService vs feature slicing met commands/events
   1. MediatR NIET nodig voor feature slicing
5. Domain event publishing - consistency
   1. Wat als 1 van de twee niet lukt: boeien vs strong consistency
   2. Lesson learned: focus niet alleen op de happy flow
   
   

## Closing Thoughts & Takeaways

- **Final lesson:** *There’s no single right way to build software—focus on principles, not dogma.*

- **Key takeaways slide:** Show 3-5 key lessons from the session.

