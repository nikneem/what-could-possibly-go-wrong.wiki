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
   
   
## Alternatieve volgorde

- Year n: Junior Dev: bestaand project [Eduard]
  - SOLID
- Year n: Medior Dev: [Sander]
  - Dependencies / inzet nieuwe technieken
    - SnakeCaseNaming example: doe iets zelfs ipv convenience library dependency (Left-pad Syndrome)
    - Licenties?
    - Werkt twee kanten op: NIH <-----> Dependency Hell
      - Transitive Dependency Explosion (kleine library geeft veel dependencies)
    - Lessons
      - Be intentional about dependencies—use them wisely, but don’t reach for a library just because it exists!
      - Prioritize maintainability and security—dependencies are a long-term commitment.
- Year n: Lead Dev: eigen project [Sander]
  - Happy Path-Driven Development
    - Teveel focus op bouw, onvoldoende aandacht voor 'bijzaken': observability, foutafhandeling, dev experience
      - Voorbeeld: livegang Mijn Fudura
      - Link met .NET Aspire (ook vanwege retries...)
    - This happens when teams focus only on the functional requirements—what the app is supposed to do—while ignoring: observability, resilience, local dev experience, perf
    - Symptoms
      - Everything works fine in dev/test, but when things go wrong in production, there’s no visibility.
      - Lack of proper logging, tracing, and metrics—so debugging issues becomes impossible.
      - No thought given to failure scenarios (e.g., what if an API call times out?).
      - Poor local development experience slows teams down.
    - Lessons
      - A strong foundation (observability, error handling, local DX) enables long-term success.
      - Functional code is what users see, but non-functional code is what keeps the system running.
      - A poor developer experience slows everything down—good tooling pays off!
- Year n: Software Architect: monolith vs microservice [Eduard]
  - Eerst high-level architectuur
  - Daarna kunnen we doorgaan richting functionele cohesie
  - Consistentie tussen services past hier ook in: eventing / message box / manual re-sync

Bonus: AI gevaar en opportunities. Don't accept the defaults

## Closing Thoughts & Takeaways

- **Final lesson:** *There’s no single right way to build software—focus on principles, not dogma.*

- **Key takeaways slide:** Show 3-5 key lessons from the session.

