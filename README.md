# Fleet-Dashboard

1. Project Title / Headline⚡ 
DriveIQ: Fleet Performance & EV Mobility Intelligence Dashboard
An interactive Power BI rental fleet analytics dashboard built to monitor booking demand, net revenue, contribution margins, and electric vehicle (EV) adoption across cities and vehicle powertrains.   

2. Short Description / PurposeThe DriveIQ 
Fleet Performance Dashboard is an executive-ready Power BI report designed to track 3K rental bookings, $136.22K in net revenue, and $50.69K in contribution margin across multiple vehicle powertrains. Featuring a dedicated Electric Fleet Spotlight and automated smart narrative insights, this tool helps fleet operations managers, mobility strategists, and revenue analysts optimize vehicle allocation, evaluate EV transition performance, and respond to peak hourly demand.  

3. Tech StackThe dashboard was built using the following tools and technologies:📊 Power BI Desktop – Core data visualization platform used to build the custom UI layout, KPI cards, line charts, and bar visuals.   
🎨 Custom UI Assets & JSON Theme (DRIVEIQ_Fleet_Intelligence) Custom SVG card backgrounds, KPI icons (dqi_kpi_*.svg), EV vehicle cutout graphics (dq_ev_cutout.png), and a bespoke blue-and-slate color palette.   
📂 Power Query – Data transformation and cleaning layer used to extract pickup hours, classify weekday vs. weekend day types, and standardize powertrain categories.   
🧠 DAX & Smart Narrative AI – Used for calculated measures (Contribution Margin, EV Booking Share %, Average Booking Per Day) and automated text insights summarizing peak demand divergences.   
📁 File Format – .pbit / .pbix for the Power BI report template and data model, and .png for dashboard previews.   4. Data SourceSource: DriveIQ Car Rental & Fleet Operations Dataset.  

Structure: Booking-level rental records categorized by City, Pickup Month, Pickup Hour, Day Type (Weekday Mon–Fri vs. Weekend Sat–Sun), and Powertrain (Electric, Gasoline, Hybrid, Plug-in Hybrid), capturing Total Bookings, Net Revenue, and Contribution Margin.   

5. Features / HighlightsBusiness Problem
Mobility and car-rental operators face fluctuating hourly booking patterns between weekdays and weekends while simultaneously managing the financial transition toward electric vehicles. Without a unified view, operations teams struggle to align fleet availability with peak pickup hours or measure whether EVs generate competitive revenue and booking share compared to traditional gasoline and hybrid models.

Goal of the Dashboard
To deliver an intuitive, modern fleet intelligence interface that:Monitors overall booking volume, net revenue, and contribution margin at a glance.Contrasts hourly rental demand across weekdays and weekends to improve fleet readiness.
Evaluates revenue contribution across Electric, Gasoline, Hybrid, and Plug-in Hybrid powertrains.Spotlights electric vehicle performance to guide sustainable fleet expansion.

-Walkthrough of Key Visuals

City & Pickup Month Slicers (Top Right): Interactive dropdown filters allowing users to slice all fleet KPIs and trends by specific cities and pickup months.

Core Fleet KPI Cards (Top Left): Three executive cards displaying 3K Total Bookings, 136.22K Net Revenue, and 50.69K Contribution Margin.Hourly Booking Demands 

(Middle Left Line Chart): Compares Average Booking Per Day across pickup hours for Weekend (Sat–Sun) versus Weekday (Mon–Fri), highlighting a sharp morning surge peaking at 10:00 AM.

Revenue By Powertrain (Bottom Left Bar Chart): Ranks net revenue across vehicle types, showing Electric leading at 57K, followed by Gasoline (35K), Hybrid (27K), and Plug-in Hybrid (17K).

Electric Fleet Spotlight Panel (Right Hero Card): A dedicated EV performance hub featuring 34.6% EV Booking Share % (with a visual progress bar), 1K Electric Bookings, a vehicle visual, and an embedded Smart Narrative box detailing key statistical takeaways.

Business Impact & InsightsEV Revenue Leadership: Electric vehicles are the single largest revenue driver ($56,985.80 out of $136.22K total net revenue) and capture over a third (34.6%) of all rental bookings, validating continued investment in EV fleet capacity.

Weekend Peak Staffing & Charging: The Smart Narrative highlights that 10:00 AM on Weekends accounts for 11.00% of average daily bookings, which are exceeding weekday 10:00 AM demand by 2.20 bookings per day. This enables managers to schedule vehicle prep and EV charging ahead of weekend morning rushes.

Powertrain Portfolio Balance: Comparing Electric ($57K) against Gasoline ($35K) and Hybrid options ($44K combined) helps procurement teams optimize fleet mix by city.

6. Screenshots / Demos : https://github.com/Yash-Chopraa/Fleet-Dashboard/blob/main/Fleet%20Dashboard.png
