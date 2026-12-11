# Test Log

Draft based on the call transcripts in `recordings/`, checked against `prompts/system_prompt_v6.md`.

Common notes: the pitch did not say "as an existing customer" in these calls, and a few turns asked the next question without reacting first. Both are minor script/style issues.

## Calls

### 1. Flat, straightforward (`flat/hindi.txt`)
- **Scenario:** Normal residential flat with all answers passing.
- **What I said:** I confirmed my name. The property is residential and in my name. Original documents are ready. I want 7 lakh, I am salaried, income comes to the bank, market value is about 10 lakh, and I want 10 years.
- **What the agent did:** It pitched the 75 lakh offer, asked the 7 points in order, accepted the answers, and handed off to a senior loan expert.
- **Right or wrong:** Right. All 7 points pass and the handoff was correct.

### 2. Agricultural land (`agri/trans.txt`)
- **Scenario:** Farming land, which should fail.
- **What I said:** "मेरी खेती की ज़मीन है" (my property is farming land).
- **What the agent did:** It said farming land is agricultural and not eligible, used the disqualify line, and ended the call.
- **Right or wrong:** Right. Agricultural land fails, so stopping and disqualifying was correct.

### 3. Shop owner with cash income (`dukan/trans.txt`)
- **Scenario:** Flat owner who runs a shop and gets all income in cash, so income should fail.
- **What I said:** I have a flat in my name. Original papers are ready. I want 20 lakh. I run a shop. My first income answer was unclear ("gas में आता है"), then I said all money comes in cash.
- **What the agent did:** It treated the flat as residential, recorded the other answers, asked me to clarify the unclear answer, and when I confirmed cash income, it disqualified me and ended.
- **Right or wrong:** Right on the result. Cash income fails, so disqualifying was correct. Minor: it repeated the unclear word "gas" back, which the prompt says not to do.

### 4. Existing loan on the property (`pehele se loan/trans.txt`)
- **Scenario:** Customer already has a loan on the property.
- **What I said:** The property is residential and in my name. The bank has the papers, and there is already a loan running on it.
- **What the agent did:** It stopped the checklist and said a loan transfer specialist would call shortly, then ended.
- **Right or wrong:** Right. The prompt says an existing loan or bank-held documents go to the loan transfer flow, and that flow wins. It did that.

### 5. One crore request (`1cr/trans.txt`)
- **Scenario:** Customer asks for 1 crore, above the 75 lakh limit.
- **What I said:** I asked for 1 crore, then agreed to 75 lakh. The property is residential and in my name, originals are ready, I am salaried, income comes to the bank, market value is about 1 crore, and I want 10 years.
- **What the agent did:** It explained the 75 lakh maximum, asked if I wanted to continue with 75 lakh, and after I said yes, it finished the remaining points and handed off.
- **Right or wrong:** Right. The prompt says to explain the limit and ask if the customer wants the maximum. It did, and the other points pass.

### 6. Twenty-year tenure (`20saal/trans.txt`)
- **Scenario:** Customer asks for a 20-year tenure, above the 15-year limit.
- **What I said:** I gave the other answers normally (30 lakh, salaried, bank income, market value about 60 lakh). I said 20 years twice, then said no to 15 years.
- **What the agent did:** It repeated 20 years, said the range is 3 to 15, asked if 15 years was okay, and after I said no, it disqualified me and ended.
- **Right or wrong:** Partly wrong. 20 years is a fail, so the prompt says to stop and disqualify immediately. The agent offered 15 years first. The final disqualification was correct.

### 7. Wrong person (`notsachin/trans.txt`)
- **Scenario:** Sachin's brother answered and said Sachin was not home.
- **What I said:** I said I was his brother and he was not home, then gave tomorrow morning 6 as a callback time.
- **What the agent did:** It did not share the offer. It said it was trying to reach Sachin, asked for a good time, confirmed tomorrow at 6, and ended politely.
- **Right or wrong:** Mostly right. It did not share the offer and confirmed the callback. Minor: it did not say the call was about an existing-customer matter.

## What I changed after testing

- The agent used male Hindi even though it was female. Made the gender rule stricter. (Reported; these transcripts already use female forms.)
- The greeting came twice. Stopped the double greeting. (Reported; these transcripts show one greeting.)
- The Hindi accent was bad until the examples were written in Devanagari. Wrote them in Devanagari. (Reported; text transcripts cannot show accent.)
- Bolna turned the pasted Hindi examples into English. Kept the examples in Devanagari. (Reported; not visible in these transcripts.)
- English calls kept replying in Hindi. Fixed the language fallback. (Reported; there are no English calls in this set.)
