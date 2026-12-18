# Prompt library

Paste these into Claude, Cursor, ChatGPT or any assistant connected to the AppHitlist MCP server. The tool names in parentheses are what the assistant should call.

## Niche check

> Is there money in habit trackers on the App Store? Use AppHitlist to look at new winners, top earners, this week's chart movers and complaint themes in Health & Fitness, then tell me whether to build one and which complaints to exploit. Name specific apps with links. (get_category_overview, find_new_winning_apps, find_top_earning_apps, find_chart_movers, get_category_complaints)

## Find an app idea from complaints

> Find complaint themes that show up across apps in Finance, then check the top two or three apps in that theme with get_app_complaints. I want a product gap backed by low-star reviews, not a generic list. (get_category_complaints, get_app_complaints, find_top_earning_apps)

## Keyword research

> Research the keyword "sleep timer" in the US App Store: popularity, difficulty, traffic and opportunity scores, which apps rank for it and related terms. Is it worth targeting? (explore_keyword)

## Keyword gap vs competitors

> Compare my app 123456789 with the competitors I track. Show the comparison table, the keyword gaps where they rank and I don't, and their recent new versions and ads. Focus on gaps I can win. (list_your_apps, get_competitor_analysis)

## My app's keyword ranks

> Where does my app 123456789 rank for its tracked keywords this month? Show the latest rank, best rank and change, and call out any keyword I dropped out of the top 50 for. (get_keyword_ranks)

## Add keywords from research

> I'm tracking "habit tracker" for my app 123456789 in the US. Research three related keywords with explore_keyword and add the two with the best opportunity scores to my tracked keywords. (explore_keyword, track_keyword)

## Ad research

> Which Meta ads have been running the longest in Food & Drink, and what hook and call to action do they use? Also show the ads for the top two apps in the category. (find_longest_running_ads, get_app_ads)

> Show paywall screens for apps that already have them, then open the paywall flow of the highest-earning one. (find_screens, get_app_screens)

## Weekly chart watch

> What climbed the US top grossing chart in Games this week and what entered the list? Separate risers from new entries, and flag any app that isn't really new to the market. (find_chart_movers)

## New winners report

> Read the latest AppHitlist new-winners report and summarize the takeaways. Give me the link and the strongest three app examples. (get_new_winners_report)

## Watchlist setup

> Follow these three apps so I get alerts: 123456789, 234567890 and 345678901. Turn alert emails on and set the digest to weekly. (follow_app, set_alert_preferences)

## Competitive teardown

> Take the app "Pocket Budget" and tell me who it competes with right now, how much each earns, which ads have run longest and what users complain about. End with three things a new entrant could do differently. (search_apps, get_app, get_app_ads, get_app_complaints, find_top_earning_apps)
