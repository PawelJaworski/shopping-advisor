Shopping Advisor

A lightweight set of custom OpenCode agents created to help brainstorm, research, and pick out products.

How it works

I configured custom agent prompts inside .opencode/agents to turn OpenCode (using its free models) into a personal shopping assistant.
* **technology geek**. Researches the newest, most capable, and technically interesting
  product options for a given need. Use by the shopping-advisor representative.
* **miser**. Evaluates products for total cost of ownership and value, cutting unnecessary
  spend while avoiding false economy. Use by the shopping-advisor representative.  
* **vox populi**. Gathers real user opinions, reviews, and long-term satisfaction signals
  for product options. Use by the shopping-advisor representative.
* **experienced shopper**. Reviews the actual offers/listings for shortlisted products,
  exposing retail traps (used, refurbished, demo/post-exhibition units, wrong variants, hidden costs,
  shady sellers) and verifying condition, exact variant, total price, and terms. Used by the
  shopping-advisor representative.

Usage

1. Clone this repository
```bash
git clone https://github.com/PawelJaworski/shopping-advisor.git
```
2. Run opencode with internet search possibility
```bash
cd shopping-advisor
OPENCODE_ENABLE_EXA=true opencode
```
3. Switch to the custom agent(s) and start asking for recommendations, e.g.
> Find the best lego set for smart 11 year old boy. PL shops only. Up to 200PLN
