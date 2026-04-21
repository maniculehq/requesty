# Requesty — Scraped Documentation

**Source:** https://requesty.ai
**Pages scraped:** 15
**Total characters:** 26512

---

## Getting Started - Requesty AI Documentation

**URL:** https://docs.requesty.ai/quickstart

Getting Started - Requesty AI Documentation
Skip to main content
Requesty AI Documentation
home page
Search documentation...
⌘
K
🚀 Getting Started
Getting Started
🌟 Features
LLM Gateway
MCP Gateway
Model Capabilities
Analytics & Monitoring
🏢 Enterprise
User Management
Groups Management
Spending Alerts
Approved Models
Guardrails
RBAC (Role-Based Access Control)
🔗 Integrations
AI Assistants
Agent SDKs
Chat Platforms
⚡ Frameworks
Python
JavaScript/TypeScript
📚 API Reference
Overview
POST
Create Chat Completion
POST
Create Message
POST
Create Image
POST
Create Embedding
GET
List Models
API Key Management
Group Management
Group Member Management
GET
Get Organization
Join us on Discord
Go to the Platform
Requesty AI Documentation
home page
Search documentation...
⌘
K
Ask AI
Search...
Navigation
🚀 Getting Started
Getting Started
Requesty is a unified gateway for 300+ AI models. Access OpenAI, Anthropic, Google, and more through a single API endpoint with built-in optimization, caching, and cost tracking.
​
Quick Start
1
Create Your Account
Sign up for free at
app.requesty.ai
to get instant access to the platform.
2
Generate API Key
Navigate to
API Keys
and create your first API key with one click.
3
Update Your Code
Change your base URL to
https://router.requesty.ai/v1
and start routing through Requesty.
​
Platform Walkthrough
​
Integration Examples
OpenAI SDK
Anthropic SDK
REST API
Drop-in replacement for OpenAI - just change the base URL and API key.
Works seamlessly with Anthropic’s client library.
Direct HTTP calls to our unified endpoint.
​
Using the OpenAI SDK
The easiest way to get started is using the OpenAI SDK with Requesty’s endpoint:
Python
Typescript
import
os
import
openai
requesty_api_key
=
"YOUR_REQUESTY_API_KEY"
# Safely load your API key
try
:
# Initialize OpenAI client
client
=
openai.OpenAI(
api_key
=
requesty_api_key,
base_url
=
"https://router.requesty.ai/v1"
,
default_headers: {
"HTTP-Referer"
:
"<YOUR_SITE_URL>"
,
# Optional
"X-Title"
:
"<YOUR_SITE_NAME>"
,
# Optional
},
)
# Example request
response
=
client.chat.completions.create(
model
=
"openai/gpt-4o"
,
messages
=
[{
"role"
:
"user"
,
"content"
:
"Hello, who are you?"
}]
)
# Check if the response is successful
if
not
response.choices:
raise
Exception
(
"No response choices found."
)
# Print the result
print
(response.choices[
0
].message.content)
except
openai.OpenAIError
as
e:
print
(
f
"OpenAI API error:
{
e
}
"
)
except
Exception
as
e:
print
(
f
"An unexpected error occurred:
{
e
}
"
)
The
HTTP-Referer
and
X-Title
headers help with analytics and improve your app’s discoverability in our platform.
​
Why Choose Requesty?
80% Cost Savings
Intelligent caching and routing automatically reduce your AI costs
300+ Models
Access all major providers through one unified API
Zero Downtime
Automatic failover ensures your app stays online
Real-time Analytics
Monitor usage, costs, and performance in one dashboard
Smart Routing
Automatically route to the best model for each request
Enterprise Ready
SOC2 compliant with RBAC, SSO, and audit logs
​
Next Steps
Explore Models
Browse our catalog of 300+ available models
View Integrations
See how to use Requesty with your favorite tools
Configure Features
Set up advanced routing and optimization
Check Analytics
Learn about our comprehensive analytics suite
Last modified on
April 8, 2026
Was this page helpful?
Yes
No
EU Routing
Route AI requests through Requesty's EU endpoint for GDPR compliance — EU processing, storage, and optional EU-only model inference
Next
⌘
I
On this page
Quick Start
Platform Walkthrough
Integration Examples
Using the OpenAI SDK
Why Choose Requesty?
Next Steps
Assistant
Responses are generated using AI and may contain mistakes.
Contact support

---

## https://router.requesty.ai/v1`

**URL:** https://router.requesty.ai/v1`

> **Error:** Client error '404 Not Found' for url 'https://router.requesty.ai/v1%60'
For more information check: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/404


---

## https://router.eu.requesty.ai/v1`

**URL:** https://router.eu.requesty.ai/v1`

> **Error:** Client error '404 Not Found' for url 'https://router.eu.requesty.ai/v1%60'
For more information check: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/404


---

## https://router.requesty.ai/v1

**URL:** https://router.requesty.ai/v1

> **Error:** Client error '404 Not Found' for url 'https://router.requesty.ai/v1'
For more information check: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/404


---

## https://router.eu.requesty.ai/v1

**URL:** https://router.eu.requesty.ai/v1

> **Error:** Client error '404 Not Found' for url 'https://router.eu.requesty.ai/v1'
For more information check: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/404


---

## Requesty

**URL:** https://app.requesty.ai/sign-up

Requesty

---

## https://router.requesty.ai/v1

**URL:** https://router.requesty.ai/v1

> **Error:** Client error '404 Not Found' for url 'https://router.requesty.ai/v1'
For more information check: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/404


---

## https://router.eu.requesty.ai/v1

**URL:** https://router.eu.requesty.ai/v1

> **Error:** Client error '404 Not Found' for url 'https://router.eu.requesty.ai/v1'
For more information check: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/404


---

## https://router.requesty.ai

**URL:** https://router.requesty.ai

> **Error:** Client error '404 Not Found' for url 'https://router.requesty.ai'
For more information check: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/404


---

## https://router.eu.requesty.ai

**URL:** https://router.eu.requesty.ai

> **Error:** Client error '404 Not Found' for url 'https://router.eu.requesty.ai'
For more information check: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/404


---

## Fallback Policies - Requesty AI Documentation

**URL:** https://docs.requesty.ai/features/fallback-policies

Fallback Policies - Requesty AI Documentation
Skip to main content
Requesty AI Documentation
home page
Search documentation...
⌘
K
🚀 Getting Started
Getting Started
🌟 Features
LLM Gateway
EU Routing
Fallback Policies
Load Balancing Policies
Latency-Based Routing
Auto Caching
Spend Limits & Rate Limits
Bring Your Own Keys
Service Accounts
MCP Gateway
Model Capabilities
Analytics & Monitoring
🏢 Enterprise
User Management
Groups Management
Spending Alerts
Approved Models
Guardrails
RBAC (Role-Based Access Control)
🔗 Integrations
AI Assistants
Agent SDKs
Chat Platforms
⚡ Frameworks
Python
JavaScript/TypeScript
📚 API Reference
Overview
POST
Create Chat Completion
POST
Create Message
POST
Create Image
POST
Create Embedding
GET
List Models
API Key Management
Group Management
Group Member Management
GET
Get Organization
Join us on Discord
Go to the Platform
Requesty AI Documentation
home page
Search documentation...
⌘
K
Ask AI
Search...
Navigation
LLM Gateway
Fallback Policies
Fallback Policies automatically retry your requests with different models if one fails, ensuring your application stays reliable even when individual providers have issues.
​
How It Works
Your request goes to the
primary model
first
If it fails (timeout, rate limit, error, etc.), the router
immediately tries the next model
This continues down the chain until a model successfully responds
Your application receives the successful response without knowing about the failures
​
Benefits
Higher success rates
- No more failed requests due to provider issues
Zero downtime
- Automatic failover without code changes
Cost optimization
- Start with cheaper models, fall back to premium ones only when needed
No stalled workflows
- Your users never see “model unavailable” errors
​
Creating a Fallback Policy
​
Step 1: Create the Policy
Go to
Routing Policies
Click “
Create Policy
”
Select “
Fallback Chain
” as the policy type
​
Step 2: Configure Your Fallback Chain
Example Setup:
Policy Name:
sonnet
Fallback Chain:
anthropic/claude-sonnet-4-5
(1 retry)
bedrock/claude-sonnet-4-5@eu-central-1
(1 retry)
Each model can have multiple retries. The router will:
Try
anthropic/claude-sonnet-4-5
once
If it fails, retry
anthropic/claude-sonnet-4-5
one more time
If still failing, move to
bedrock/claude-sonnet-4-5@eu-central-1
and try twice
Continue down the chain until success
​
Step 3: Use the Policy in Your Code
This is the critical step:
You need to change your
model
parameter to reference your policy.
After creating a policy named
sonnet
, you’ll see it in your models list as:
policy/sonnet
Update your code to use this model identifier:
Python
TypeScript
cURL
from
openai
import
OpenAI
client
=
OpenAI(
base_url
=
"https://router.requesty.ai/v1"
,
api_key
=
"your-requesty-api-key"
)
response
=
client.chat.completions.create(
model
=
"policy/sonnet"
,
# ← Use your policy name here
messages
=
[{
"role"
:
"user"
,
"content"
:
"Hello!"
}]
)
How to find your policy reference:
Go to your
Routing Policies
Click the
copy button
next to your policy name
Paste it directly into your
model
parameter
​
Use Cases
​
Cost-Effective GPT Chain
Start with cheaper models, only use expensive ones if needed:
Policy: cost-effective-gpt
├─ openai/gpt-4o-mini (2 retries)
├─ openai/gpt-4o (1 retry)
└─ openai/gpt-5.2 (1 retry)
​
Multi-Provider Reliability
Distribute across providers for maximum uptime:
Policy: multi-provider-safe
├─ openai/gpt-5.2 (1 retry)
├─ anthropic/claude-sonnet-4-5 (1 retry)
└─ google/gemini-2.5-pro (1 retry)
​
Regional Failover
Try regional endpoints before falling back to global:
Policy: regional-claude
├─ bedrock/claude-sonnet-4-5@eu-central-1 (2 retries)
└─ anthropic/claude-sonnet-4-5 (2 retries)
​
How Retries Work
Each model in the chain can have
0-10 retries
. The router uses:
Exponential backoff
- Wait time increases between retries (500ms → 1s → 2s → 4s)
Jitter
- Random variation (±10%) to prevent thundering herd
Immediate failover
- On non-retryable errors (invalid request, auth failure)
Model Compatibility:
Make sure all models in your fallback chain support your request parameters (context length, features like streaming, tool calling, etc.). If a model can’t handle the request, the policy will skip to the next model without warning.
​
Key Selection (BYOK)
For each model, you can choose which API key to use:
Requesty provided key
- Use Requesty’s managed keys (default)
My own key
- Use your Bring-Your-Own-Key (BYOK) credentials
Try Requesty provided key first, then use my own
- Fallback to BYOK if Requesty key fails
Try my own key first, then Requesty’s
- Prefer BYOK, fallback to Requesty
​
Monitoring & Debugging
Track your fallback policy performance:
Go to
Analytics
Filter by your policy name
See which models succeeded, failed, and how often fallback occurred
​
FAQ
What happens if all models in the chain fail?
The request returns an error with details about the last model attempted. You’ll see all the failures in your request logs.
Can I nest policies?
Yes! A fallback policy can reference another policy as one of its fallback options. For example:
Policy A (fallback):
├─ openai/gpt-4
└─ policy/multi-provider-backup  ← Another policy
Do I get charged for failed attempts?
No. You only pay for successful requests that return tokens. Failed attempts don’t incur costs.
How do I update a policy?
Click the edit icon next to your policy in the
Routing Policies
page. Changes take effect immediately - no code deployment needed.
Last modified on
December 13, 2025
Was this page helpful?
Yes
No
Previous
Load Balancing Policies
Distribute traffic across models with weighted routing
Next
⌘
I
On this page
How It Works
Benefits
Creating a Fallback Policy
Step 1: Create the Policy
Step 2: Configure Your Fallback Chain
Step 3: Use the Policy in Your Code
Use Cases
Cost-Effective GPT Chain
Multi-Provider Reliability
Regional Failover
How Retries Work
Key Selection (BYOK)
Monitoring & Debugging
FAQ
Assistant
Responses are generated using AI and may contain mistakes.
Contact support

---

## Auto Caching - Requesty AI Documentation

**URL:** https://docs.requesty.ai/features/auto-caching

Auto Caching - Requesty AI Documentation
Skip to main content
Requesty AI Documentation
home page
Search documentation...
⌘
K
🚀 Getting Started
Getting Started
🌟 Features
LLM Gateway
EU Routing
Fallback Policies
Load Balancing Policies
Latency-Based Routing
Auto Caching
Spend Limits & Rate Limits
Bring Your Own Keys
Service Accounts
MCP Gateway
Model Capabilities
Analytics & Monitoring
🏢 Enterprise
User Management
Groups Management
Spending Alerts
Approved Models
Guardrails
RBAC (Role-Based Access Control)
🔗 Integrations
AI Assistants
Agent SDKs
Chat Platforms
⚡ Frameworks
Python
JavaScript/TypeScript
📚 API Reference
Overview
POST
Create Chat Completion
POST
Create Message
POST
Create Image
POST
Create Embedding
GET
List Models
API Key Management
Group Management
Group Member Management
GET
Get Organization
Join us on Discord
Go to the Platform
Requesty AI Documentation
home page
Search documentation...
⌘
K
Ask AI
Search...
Navigation
LLM Gateway
Auto Caching
Requesty’s auto caching automatically caches long system prompts and repeated content to reduce costs on providers that support prompt caching (Anthropic, Gemini). This is especially effective for applications with large knowledge bases or system prompts — cache hits are billed at a fraction of the normal input token cost.
The router provides an
auto_cache
flag that allows you to explicitly control the caching behavior for your requests on supported providers.
​
How Auto Cache Works
The
auto_cache
flag is a boolean parameter that can be sent within a custom
requesty
field in your request payload.
"auto_cache": true
: This will instruct the router to attempt to cache the response from the provider. If a similar request has been cached previously, it might be served from the cache (depending on the provider’s caching strategy and TTL).
"auto_cache": false
: This will instruct the router to bypass any automatic caching logic for this specific request and always fetch a fresh response from the provider.
If
auto_cache
is not provided
: The router falls back to a default caching behavior which can depend on the origin of the request (e.g., calls from Cline or Roo Code default to caching).
This flag provides an explicit override to the default caching logic determined by the request origin or other implicit factors.
​
How to Use Auto Cache
To use the
auto_cache
flag, include it within the
requesty
object in your request.
{
"model"
:
"openai/gpt-4"
,
"messages"
: [{
"role"
:
"user"
,
"content"
:
"Tell me a joke."
}],
"requesty"
: {
"auto_cache"
:
true
}
}
​
Example with Auto Cache
This example demonstrates how to set the
auto_cache
flag using the OpenAI Python client. The
requesty
field is passed as an additional parameter.
​
Python
import
openai
requesty_api_key
=
"YOUR_REQUESTY_API_KEY"
# Safely load your API key
client
=
openai.OpenAI(
api_key
=
requesty_api_key,
base_url
=
"https://router.requesty.ai/v1"
,
)
system_prompt
=
"YOUR ENTIRE KNOWLEDGEBASE"
# Replace this with you actual long prompt
response
=
client.chat.completions.create(
model
=
"vertex/anthropic/claude-3-7-sonnet"
,
messages
=
[
{
"role"
:
"system"
,
"content"
: system_prompt},
{
"role"
:
"user"
,
"content"
:
"What is the capital of France?"
}
],
extra_body
=
{
"requesty"
: {
"auto_cache"
:
True
}
}
)
print
(
"Response:"
, response.choices[
0
].message.content)
​
Javascript
import
OpenAI
from
'openai'
;
const
client
=
new
OpenAI
({
apiKey:
"YOUR_REQUESTY_API_KEY"
,
baseURL:
"https://router.requesty.ai/v1"
,
});
// Make request with auto_cache enabled
const
response
=
await
client
.
chat
.
completions
.
create
({
model:
"anthropic/claude-3-7-sonnet-latest"
,
messages:
[
{
role:
"system"
,
content:
"YOUR ENTIRE KNOWLEDGEBASE"
},
{
role:
"user"
,
content:
"What is the capital of France?"
}
],
requesty:
{
auto_cache:
true
}
});
console
.
log
(
"Response:"
,
response
.
choices
[
0
].
message
.
content
);
​
Important Notes
Explicit Control
:
auto_cache
provides explicit control.
true
attempts to cache,
false
prevents caching for providers where cache writes incur extra costs.
Default Behavior
: If
auto_cache
is not specified in the
requesty
field, the caching behavior reverts to defaults.
Provider Support
: This flag is respected by providers/models where cache writes incur extra costs, e.g. Anthropic and Gemini.
​
Managed Caching
If you want Requesty to manage caching on your behalf — including custom TTL, cache warming, or advanced caching strategies — reach out to
[email protected]
and we’ll help you set it up.
Last modified on
April 8, 2026
Was this page helpful?
Yes
No
Previous
Spend Limits & Rate Limits
Control spending with project or API key limits, and handle provider rate limits with routing policies
Next
⌘
I
On this page
How Auto Cache Works
How to Use Auto Cache
Example with Auto Cache
Python
Javascript
Important Notes
Managed Caching
Assistant
Responses are generated using AI and may contain mistakes.
Contact support

---

## Unified LLM Gateway | Govern & Optimize AI Models

**URL:** https://www.requesty.ai/

Unified LLM Gateway | Govern & Optimize AI Models
Trusted by 50,000+ developers worldwide
The AI Gateway for
Production
400+ models. Real-time analytics. Intelligent routing.
Zero data retention. EU hosting. One line of code.
Start for free
Read the docs
Trusted by teams at
400+
Models
99.99%
Uptime
<20ms
Failover
75B+
Tokens/day
Your AI ops, at a glance
Heatmaps, cost breakdowns, cache gauges across all your AI providers.
Total Requests
143.2K
+18.7%
vs last month
Across all providers and models. Peak: 8.2K/hr at 14:00 UTC.
Total Cost
$1,247
-12.3%
vs last month
Down from $1,422 last month thanks to semantic caching and smart routing.
Cache Hit Rate
37.2%
+4.2%
vs last month
52.8K cache hits saved $462 this month. Semantic matching enabled.
Uptime
99.97%
30 days
Auto-failover triggered 3 times. Zero downtime for your users.
Latency Distribution
low
med
high
<50ms
<200ms
<500ms
<1s
<2s
>2s
00:00
06:00
12:00
18:00
24:00
Cache Performance
37.2%
Hit Rate
52.8K
Hits
89.4K
Misses
$462
Saved
Daily Cost by Model
7 days
30 days
90 days
Mon
Tue
Wed
Thu
Fri
Sat
Sun
opus-4.6
gpt-5.4
gemini-3.1-pro
deepseek-r3
llama-4
By Model
opus-4.6
$426
34.2
%
gpt-5.4
$318
25.5
%
gemini-3.1-pro
$244
19.6
%
deepseek-r3
$159
12.7
%
llama-4
$100
8
%
Total
143.2K requests
$1,247
🐍
Python
⬢
Node.js
//
cURL
from
openai
import
OpenAI
client = OpenAI(
base_url=
"https://router.requesty.ai/v1"
,
api_key=
"your-requesty-key"
)
response = client.chat.completions.create(
model=
"anthropic/claude-sonnet-4-20250514"
,
messages=[{
"role"
:
"user"
,
"content"
:
"Hello!"
}]
)
print
(response.choices[0].message.content)
Plug & Play
Integrate in
a minute
Integrate Requesty in just 3 lines of code. No changes to your existing stack. Use the OpenAI SDK you already know.
OpenAI-compatible API, works with any SDK
No vendor lock-in. Switch models with one line
Automatic failover & load balancing included
Infrastructure
Intelligent Infrastructure
Advanced routing, policies, and reliability built-in
Geo-Based Routing
Route requests to the nearest region automatically. EU data stays in Frankfurt, US in Virginia, APAC in Singapore. Full data residency compliance.
Policy-Based Controls
Set spending limits, model restrictions, and rate limits per user, team, or API key. Policies cascade from organization to individual level.
Automatic Failover
When a provider goes down, traffic switches to the next best option in under 20ms. Zero downtime, zero manual intervention.
Agent Routing Policies
Define routing strategies per agent. Assign preferred models, fallback chains, and cost caps so each agent gets the right model for the job.
Request Routing
Live
eu-west-1
Frankfurt
Primary
Latency:
12ms
Requests:
14.2K/min
us-east-1
Virginia
Active
Latency:
8ms
Requests:
22.1K/min
ap-southeast-1
Singapore
Active
Latency:
18ms
Requests:
6.8K/min
Data Residency
EU requests → eu-west-1 only
Observability
Real-time Observability
Complete visibility into your AI infrastructure. Monitor costs, performance, and usage across all providers.
Cost Analytics
Track spending by model, user, and team in real-time. See exactly where every dollar goes across all your AI providers.
Performance Monitoring
Monitor latency, success rates, and token usage across every provider. Get alerted before issues impact your users.
Usage Insights
Understand which models, teams, and users drive consumption. Make data-driven decisions about your AI infrastructure.
Agent Analytics
Track latency, cost, and success rates per agent. See which agents perform best and where bottlenecks hide.
Cost by Model
7 days
30 days
Cost
$1,247
Requests
143.2K
Tokens
48.2M
Avg Latency
412ms
M
T
W
T
F
S
S
opus-4.6
gpt-5.4
gemini-3.1-pro
deepseek-r3
llama-4
Security
Governance & Guardrails
Enterprise-grade security and control. Protect sensitive data, enforce policies, and manage teams with precision.
PII Detection & Scrubbing
Automatically detect and redact personal data before it reaches the model. Emails, phone numbers, SSNs, credit cards, all scrubbed in real-time.
Content Guardrails
Enforce content policies, block prompt injections, and filter harmful outputs. Protect your users and your brand automatically.
Team Management
Role-based access with Owner, Admin, Developer, and Viewer roles. Set per-team budgets, model allowlists, and usage quotas.
Audit Logs
Complete audit trail of every action. Track who did what, when, and from where. Export logs for compliance and forensics.
PII Scanner
Active
Incoming Request
"
Please help
john.doe@acme.com
with account #
4521-8834-1290
"
Detected
EMAIL
ACCOUNT_ID
Scrubbed Output
"
Please help
[EMAIL]
with account
[ACCOUNT_ID]
"
2 entities detected • Scrubbed in 3ms
Questions & Answers
What is Requesty?
An AI gateway between your app and 400+ LLM providers. Change your base URL to router.requesty.ai and instantly get intelligent routing, fallbacks, cost optimization, caching, governance, and observability.
How do I integrate?
One line of code: client = OpenAI(base_url='https://router.requesty.ai/v1', api_key='your-key'). Works with all major SDKs.
How does it reduce costs?
Smart routing to cheaper equivalent models, caching, automatic fallback from expensive providers, per-user spending limits, and real-time cost analytics.
Does it work with Cursor, Cline, Continue?
Yes. Native OAuth integrations. Any model, unlimited requests, no rate limits.
How does pricing work?
5% markup on model costs. All features included. Enterprise plans available with volume discounts.
Can I use my own API keys?
Yes. Bring your own keys for any provider while getting Requesty's routing and observability. Or use our unified key.
Start building with Requesty
One line of code. 400+ models. Full control.
Get started free
Speak to founders
app.requesty.ai/analytics
R
Requesty
Balance
+ Top Up
$4,182.14
OBSERVABILITY
Analytics
Leaderboard
Logs
Audit Logs
AI GATEWAY
Model Library
Model Discovery
MCP Gateway
CONFIGURATIONS
Prompt Library
API Keys
Routing Policies
Bring Your Own Keys
My Groups
ADMIN
Admin Panel
Settings
T
Thibault Jaigu
Analytics
7 Days
30 Days
This Month
General
Advanced
Security
Cost Overview
$445.95
Request Volume
123,200
Token Usage
30.4M
Total Request Latency
407ms
Model Usage
5
models
Model
Requests
Tokens
Cost
Avg Latency
opus-4.6
42,180
(
34.2
%)
18.4
M
(
38.0
%)
$
163.15
892
ms
gpt-5.4
31,420
(
25.5
%)
12.8
M
(
26.4
%)
$
114.70
445
ms
gemini-3.1
24,100
(
19.6
%)
9.6
M
(
19.8
%)
$
81.20
512
ms
deepseek-r3
15,600
(
12.7
%)
5.2
M
(
10.7
%)
$
52.90
380
ms
mistral-large
9,900
(
8.0
%)
2.4
M
(
5.0
%)
$
34.00
310
ms
Filters
Group:
model
Metric:
cost
Calc:
sum
Time:
7d
Group:
day
Reset
Refresh
Sum of Cost by Model Over Time
$445.95
opus-4.6
gpt-5.4
gemini-3.1
deepseek-r3
mistral-large
Data Summary
5
series
Export CSV
Model
Total
Feb 24
Feb 25
Feb 26
Feb 27
Feb 28
Mar 1
Mar 2
Mar 3
opus-4.6
$
163.15
$
18.40
$
20.15
$
22.30
$
19.80
$
21.45
$
23.20
$
17.75
$
20.10
gpt-5.4
$
114.70
$
12.50
$
13.20
$
15.80
$
14.20
$
14.80
$
16.40
$
12.80
$
15.00
gemini-3.1
$
81.20
$
8.30
$
9.40
$
11.20
$
10.80
$
10.20
$
11.60
$
9.20
$
10.50
deepseek-r3
$
52.90
$
5.80
$
5.90
$
7.40
$
6.50
$
7.20
$
7.00
$
6.10
$
7.00
mistral-large
$
34.00
$
3.20
$
3.50
$
4.60
$
4.50
$
4.80
$
5.00
$
3.90
$
4.50
PII Detected & Scrubbed
Auto-scrub
36 entities
Threats Blocked
Guardrails
10 blocked
Audit Events
11,860
Expired Keys Revoked
Auto-revoke
9 keys
Live Audit Log
LIVE
Export
14:23:47
API key sk-***8f2a authenticated
ok
14:23:46
PII scan: 0 entities in req_a8f2
clean
14:23:45
Routed to opus-4.6 (EU-west)
ok
14:23:44
Guardrail: content policy passed
pass
14:23:42
PII detected: 2 emails scrubbed
scrubbed
14:23:41
API key sk-***3d1b rate limit check
ok
Active Groups
5
84 members
Active Policies
18
all enforced
PII Redactions Today
247
100% scrubbed
Budget Utilization
67.4%
$14,518 / $21,500
Groups & Policies
5
groups
+ New Group
Group
Members
Spending Limit
PII Redaction
Guardrails
Models
Region
Engineering
24
$
3,241
/ $
5,000
ON
strict
12 models
EU
Marketing
8
$
892
/ $
1,500
ON
standard
5 models
EU
Research
15
$
7,820
/ $
10,000
ON
permissive
All
EU + US
Customer Support
32
$
1,445
/ $
2,000
ON

[SCRAPER NOTE: This page was truncated by the scraper due to length. Content continues on the live page.]

---

## Unified LLM Gateway | Govern & Optimize AI Models

**URL:** https://www.requesty.ai/solution/llm-routing

Unified LLM Gateway | Govern & Optimize AI Models
Intelligent Routing
Smart
LLM Routing
Automatically route requests to the best model based on cost, latency, and availability. One API, 400+ models.
Get started free
View documentation
Routing
Intelligent Routing
Automatically route requests to the best model based on cost, latency, and availability. One API, 400+ models.
Automatic Failover
When a provider goes down, traffic switches to the next best option in under 20ms. Zero downtime, zero manual intervention required.
Geo-Based Routing
Route requests to the nearest region automatically. EU data stays in Frankfurt, US in Virginia. Full data residency compliance built-in.
Custom Routing Policies
Define routing rules per team, per use case, per API key. Set spending limits, model restrictions, and rate limits that cascade from org to user level.
Agent Routing
Define routing strategies per agent. Assign preferred models, fallback chains, and cost caps so each agent gets the right model for the job.
Failover Monitor
14:23:47 UTC
14:23:47
OpenAI gpt-5.4 endpoint degraded
→
14:23:47
Failover initiated →
Anthropic opus-4.6
14:23:47
Failover complete in
18ms
14:23:48
All traffic routed to Anthropic
Provider Health
OpenAI
Degraded
Anthropic
Healthy
Google
Healthy
One Line to Smart Routing
Change one line of code to start using intelligent routing
terminal
cURL
# Replace: https://api.openai.com/v1
# With:    https://router.requesty.ai/v1
curl
https://router.requesty.ai/v1/chat/completions
\
-H
"Authorization: Bearer $REQUESTY_API_KEY"
\
-H
"Content-Type: application/json"
\
-d
'
{
"model": "anthropic/claude-sonnet-4-20250514", "messages": [...]
}
'
Auto Failover
Geo-Routing
Custom Policies
Start routing
smarter
today
$6 in free credits. No credit card required.
Get started free
View pricing

---

## Unified LLM Gateway | Govern & Optimize AI Models

**URL:** https://www.requesty.ai/solution/integrations

Unified LLM Gateway | Govern & Optimize AI Models
Plug & Play
Works With
Your Stack
OpenAI-compatible API. Drop-in replacement for any OpenAI SDK. Works with LangChain, LlamaIndex, Vercel AI SDK, and more.
Get started free
View documentation
Integrations
Works With Your Stack
OpenAI-compatible API. Drop-in replacement for any OpenAI SDK. Zero refactoring needed.
OpenAI Compatible
Drop-in replacement for the OpenAI API. Change one line of code, keep your entire codebase. Full compatibility with chat completions, embeddings, and more.
Python & Node.js SDKs
Works with the official OpenAI Python and Node.js packages out of the box. No custom SDK needed, no wrapper libraries.
Framework Support
Native compatibility with LangChain, LlamaIndex, Vercel AI SDK, and CrewAI. Plug Requesty into your existing AI pipelines instantly.
400+ Models, One API
Access Anthropic, OpenAI, Google, DeepSeek, Meta, Mistral and more through a single endpoint. Switch models without changing code.
API Compatibility
100%
Before
client = OpenAI(
api_key="sk-..."
)
After (one line change)
client = OpenAI(
api_key="req-...",
base_url="https://router.requesty.ai/v1"
)
Chat Completions
Embeddings
Streaming
Function Calling
Vision
One Line to 400+ Models
Use the OpenAI Python package with Requesty's base URL
main.py
Python
from
openai
import
OpenAI
client
=
OpenAI
(
base_url
=
"https://router.requesty.ai/v1"
,
api_key
=
"your-requesty-key"
)
# Access any model from any provider
response
=
client
.
chat
.
completions
.
create
(
model
=
"anthropic/claude-sonnet-4-20250514"
,
messages
=
[
{
"role"
:
"user"
,
"content"
:
"Hello!"
}
]
)
OpenAI Compatible
Streaming Support
Function Calling
Start integrating with
Requesty
$6 in free credits. No credit card required.
Get started free
View pricing
