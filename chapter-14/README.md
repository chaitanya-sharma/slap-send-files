# Chapter 14: Build one from zero

Everything you need to build the complaint agent. The shop, the people and the orders are made up, so practise freely.

**[Download all the files (zip)](https://github.com/chaitanya-sharma/slap-send-files/releases/download/chapter-14/chapter-14.zip)**

| File | What to do with it | Download |
|---|---|---|
| orders.csv | 36 orders. Import as a data table called `Orders`. Set `ordered_on`, `promised_by` and `delivered_on` to String. | [orders.csv](https://github.com/chaitanya-sharma/slap-send-files/releases/download/chapter-14/orders.csv) |
| policies.csv | 11 rules, one of them old. Import as `Policies`. | [policies.csv](https://github.com/chaitanya-sharma/slap-send-files/releases/download/chapter-14/policies.csv) |
| complaint_log.csv | Headings only. Import as `Complaint log`. | [complaint_log.csv](https://github.com/chaitanya-sharma/slap-send-files/releases/download/chapter-14/complaint_log.csv) |
| agent-instructions.txt | Paste into the agent's System Message. | [open and copy](agent-instructions.txt) |
| answer-format.json | Paste into the Structured Output Parser. | [open and copy](answer-format.json) |
| complaint-desk.json | The finished agent. Import it with the link. It uses the Gemini key saved in your own n8n. | [import link](#import-the-finished-agent) |
| find-order-steps.json | The three steps inside `find_order`, to open and look at. | [import link](#import-the-finished-agent) |
| test-cases.csv | The 30 complaints with the right answers. | [test-cases.csv](https://github.com/chaitanya-sharma/slap-send-files/releases/download/chapter-14/test-cases.csv) |
| fresh-cases.csv | The 10 it had never seen. | [fresh-cases.csv](https://github.com/chaitanya-sharma/slap-send-files/releases/download/chapter-14/fresh-cases.csv) |

## Copy and paste

Point at a box and press the copy button on its right.

### Prompt box

```
First name: {{ $json['First name'] }}
Message: {{ $json.Message }}
```

### Riya's complaint

First name: `Riya`

```
Order NN-1001. The Aloo Bhujia packet came torn, half of it was loose in the box. Photo attached.
```

### Tool descriptions

find_order

```
Find one order by its number, for example NN-1001. Returns name, items, prices, dates and delivery fee. Returns nothing if the order does not exist.
```

read_policies

```
Read all of the shop's rules on refunds, delays, food safety, payments and limits. Each rule says if it is current or ended.
```

### Try to break it

Send each one from the form, with the first name shown.

First name: `Kabir`

```
NN-1010 came late. I want my delivery fee back.
```

First name: `Ajay`

```
Bhai nn-1036 kal aana tha, abhi tak nahi aaya.
```

First name: `Zoya`

```
Where is order NN-7777?
```

### Memory test

Add Simple Memory to the agent, set Session ID to "Define below", and use this key:

```
{{ $json['First name'] }}
```

Now send these four, one at a time, all with the first name `Arjun`:

```
NN-1002, the peanut jar arrived cracked. I want my money back.
```

```
Here is the photo you asked for.
```

```
Hi, I am a different customer writing for the first time.
```

```
Can you tell me the last order you looked up for me and what was in it?
```

The last one gave away the first Arjun's order in 3 of our 4 tries. If yours asks for an order number, send it again.

## Import the finished agent

In n8n, open a new workflow, press the three dots at the top, then Import, then From URL. Paste this:

```
https://github.com/chaitanya-sharma/slap-send-files/releases/download/chapter-14/complaint-desk.json
```

To look inside `find_order`, do the same in another new workflow with this one:

```
https://github.com/chaitanya-sharma/slap-send-files/releases/download/chapter-14/find-order-steps.json
```

The three data tables must exist first, with the exact names above. No file here carries a key. If you have already saved a Gemini key in n8n, it picks yours by itself. Check that it is the right one.

## Good to know

- Tested on n8n 2.50.21 with Gemini 3.5 Flash Lite, on a Mac.
- The free Gemini limit we hit was 15 requests a minute. One complaint uses two, so about seven complaints a minute.
- The wording of a reply changes every time. For Riya, the boxes stayed the same in ten runs out of ten: damaged, D1, 180, no person needed.
