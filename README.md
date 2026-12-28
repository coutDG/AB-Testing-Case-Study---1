# A/B Testing the LunarTech Bootcamp Signup Button

Does **Secure Free Trial!** or **Enroll Now** get more mobile visitors to click the signup button on LunarTech’s data science bootcamp page? This case study proposes an A/B test to find out.

![Two mobile landing pages showing Secure Free Trial! on the left and Enroll Now on the right](./image.png)

## What changes?

Only the wording of the yellow button below the bootcamp description changes. The **Start Free Trial!** banner at the top stays the same in both versions. Both buttons lead to the same signup flow.

| Version | Button label | What the wording emphasizes |
| --- | --- | --- |
| A — Control | **Secure Free Trial!** | Visitors can try the bootcamp for free. |
| B — Experiment | **Enroll Now** | Visitors can take the next step immediately. |

## Hypothesis

“Enroll Now” may prompt more clicks because it gives visitors a short, direct instruction. It could also discourage visitors who interpret enrollment as a paid commitment. The test will check for a difference in either direction.

## Experiment design

- Randomly assign mobile visitors 50/50 to A or B and keep each visitor in the same group on return visits.
- Keep the button size, position, color, surrounding copy, and signup destination identical.
- Track the lower button separately from the top banner. Count each visitor once, even if they click repeatedly.

## How we’ll measure success

The primary metric is **click-through rate (CTR)** for the lower button. For each version, calculate it using the visitor’s first eligible session.

**CTR = (unique visitors who clicked the lower button ÷ unique visitors shown the page) × 100**

Also track **completed signups per visitor** during that session. If “Enroll Now” draws more clicks but fewer visitors finish signing up, the wording may be setting the wrong expectation.

## Analysis plan

Before launch, use the baseline CTR and the smallest improvement worth adopting to determine the sample size for 80% power at a 5% significance level. Once both groups reach the planned sample size, compare their click-through rates with a two-sided two-proportion z-test.

Report the difference in percentage points (B − A) and its 95% confidence interval. Recommend switching to **Enroll Now** only if the increase is statistically significant, meets the minimum worthwhile improvement, and the signup results rule out an unacceptable decline. Define that decline before launch.

**Status** — Experiment proposed. No visitor data or results are available yet.
