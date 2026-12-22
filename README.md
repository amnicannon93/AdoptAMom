<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Adopt a Mom This Christmas</title>
<style>
  :root { --red:#9e2b32; --green:#1f4d3a; --cream:#fbf6ee; --ink:#2b2523; --gold:#c9a24b; }
  * { box-sizing:border-box; margin:0; padding:0; }
  body { font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,Arial,sans-serif; background:var(--cream); color:var(--ink); line-height:1.6; padding-bottom:110px; /* keeps chat button off the text */ }
  h1,h2,h3 { font-family:Georgia,"Times New Roman",serif; line-height:1.25; }
  header { background:var(--green); color:#fff; text-align:center; padding:64px 20px; border-bottom:6px solid var(--gold); }
  header h1 { font-size:clamp(2rem,6vw,3.2rem); margin-bottom:14px; }
  header p { max-width:620px; margin:0 auto; font-size:1.15rem; }
  main { max-width:860px; margin:0 auto; padding:0 20px; }
  section { margin-top:48px; }
  h2 { color:var(--red); text-align:center; font-size:1.7rem; margin-bottom:20px; }
  .grid { display:grid; gap:18px; grid-template-columns:repeat(auto-fit,minmax(240px,1fr)); }
  .card { background:#fff; border-radius:14px; padding:24px; box-shadow:0 3px 14px rgba(0,0,0,.08); border-top:5px solid var(--red); }
  .card.adopt { border-top-color:var(--green); }
  .card h3 { margin-bottom:8px; }
  .say { display:inline-block; margin-top:14px; padding:6px 14px; border-radius:20px; background:var(--cream); font-weight:600; }
  ol.steps { list-style:none; counter-reset:s; }
  ol.steps li { counter-increment:s; position:relative; padding:4px 0 18px 54px; }
  ol.steps li::before { content:counter(s); position:absolute; left:0; top:2px; width:36px; height:36px; border-radius:50%; background:var(--red); color:#fff; display:flex; align-items:center; justify-content:center; font-weight:700; }
  .box { background:#fff; border-radius:14px; padding:24px 24px 24px 44px; box-shadow:0 3px 14px rgba(0,0,0,.08); }
  .cta { background:var(--red); color:#fff; border-radius:14px; padding:30px 22px; text-align:center; }
  .cta h2 { color:#fff; margin-bottom:8px; }
  footer { text-align:center; margin-top:40px; padding:0 20px; font-size:.95rem; }
</style>
</head>
<body>

<header>
  <h1>Adopt a Mom This Christmas</h1>
  <p>Moms give their all at Christmas and are used to getting nothing in return. Let's change that.</p>
</header>

<main>
  <section>
    <h2>Which one are you?</h2>
    <div class="grid">
      <div class="card">
        <h3>I'd like to be adopted</h3>
        <p>You're a mom who does the planning, wrapping, cooking and remembering. It's your turn to be thought of.</p>
        <span class="say">Chat: "I want to be adopted"</span>
      </div>
      <div class="card adopt">
        <h3>I'd like to adopt a mom</h3>
        <p>You want to brighten a mom's season with a card, a small gift, a meal or an act of kindness.</p>
        <span class="say">Chat: "I want to adopt a mom"</span>
      </div>
    </div>
  </section>

  <section>
    <h2>How it works</h2>
    <ol class="steps">
      <li><strong>Open the chat.</strong> Tap the chat button in the bottom-right corner of this page.</li>
      <li><strong>Pick your role.</strong> Tell us if you want to be adopted or adopt a mom.</li>
      <li><strong>Answer a few questions.</strong> It's a short intake so we can find a good fit.</li>
      <li><strong>Get linked up.</strong> We'll connect you with someone who has signed up for the other role.</li>
    </ol>
  </section>

  <section>
    <h2>What we'll ask</h2>
    <ul class="box">
      <li>Your first name and the best way to reach you</li>
      <li>Your city or general area</li>
      <li><em>Moms:</em> what would make you feel appreciated, and a few of your favorite things</li>
      <li><em>Adopters:</em> what you'd like to give and your rough budget</li>
      <li>Anything we should know, such as allergies or delivery preferences</li>
    </ul>
  </section>

  <section>
    <h2>Keeping it kind and safe</h2>
    <ul class="box">
      <li>You must be 18 or older to sign up.</li>
      <li>Please don't share your home address, bank or card details in the chat.</li>
      <li>No one should ever be asked to send money.</li>
      <li>Matches depend on who has signed up, so timing can vary. Kindness after December 25 still counts.</li>
    </ul>
  </section>

  <section class="cta">
    <h2>Ready to make a mom's day?</h2>
    <p>Tap the chat button in the bottom-right corner to get started.</p>
  </section>
</main>

<footer>Made with love for the moms who make Christmas happen.</footer>

<!-- Chat widget (bottom-right). Keep this just before </body>. -->
<script src="https://messaging.us-1.poly.ai/widget/74AoFKboWfIk4yA0aBWgDjJf054chsDrrbH_9A8GycA.js"></script>
</body>
</html>
