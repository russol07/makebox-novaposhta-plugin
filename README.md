# MakeBox for Nova Poshta

Work with your own Nova Poshta business cabinet from Claude: find towns, branches and parcel lockers, quote price and delivery date, create, edit and delete waybills, track parcels, print waybills and stickers, build registers, and order returns, redirection and data changes. You approve every change.

## Install
In Claude Code:

```
/plugin install makebox-novaposhta --marketplace russol07/makebox-novaposhta-plugin
```

On older Claude Code versions:

```
/plugin marketplace add russol07/makebox-novaposhta-plugin
/plugin install makebox-novaposhta@makebox-novaposhta
```

## How it works
1. Sign in at https://ua.makebox.ai with your MakeBox login and choose a plan that includes Nova Poshta.
2. On https://ua.makebox.ai/account/connections paste the API key from your Nova Poshta business cabinet (Settings → Security → API keys). It is checked right away and stored encrypted; the assistant never sees it.
3. Install this plugin (it adds the connector `https://ua.makebox.ai/mcp/novaposhta`) and sign in when Claude asks.

## What is included
- Agent `makebox-novaposhta-manager`.
- Skills: connect and status, find branches and recipients, create a waybill, track and print, returns and changes.
- Field guide: ids, service types, money on delivery, parcel lockers.

## Safety
- Every change (waybills, recipients, registers, returns, redirection, changes) is shown to you and sent only with your explicit approval.
- Print links are MakeBox links valid for 15 minutes; your API key never appears in them.
- MakeBox does not store your customers' names, phones or addresses.

## Support
sales@makebox.ai

MakeBox for Nova Poshta is a product of MakeBox AI (Cyfra LLC). It is not affiliated with, endorsed or sponsored by Nova Poshta.
