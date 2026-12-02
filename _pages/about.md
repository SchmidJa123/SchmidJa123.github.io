---
permalink: /
title: ""
author_profile: false
redirect_from: 
  - /about/
  - /about.html
---

<section class="hero">
<figure class="hero__portrait">
<img src="{{ site.baseurl }}/images/{{ site.author.avatar }}" alt="Portrait of {{ site.author.name }}" />
</figure>
<div class="hero__body">
<p class="hero__eyebrow">PhD Candidate in Economics</p>
<h1 class="hero__name">{{ site.author.name }}</h1>
<p class="hero__affil">University of Mannheim &middot; ZEW Mannheim &middot; University of Freiburg</p>
<p class="hero__bio">I am an Economics PhD candidate at the Center for Doctoral Studies in Economics (CDSE) at University of Mannheim and a researcher at ZEW (Leibniz Center for European Economic Research). My supervisors are <a href="https://www.eckhardjaneba.eu/" target="_blank" rel="noopener noreferrer">Eckhard Janeba</a> and <a href="https://sites.google.com/view/siegloch/" target="_blank" rel="noopener noreferrer">Sebastian Siegloch</a>. I recently joined the chair of <a href="https://www.kristina-strohmaier.de/" target="_blank" rel="noopener noreferrer">Kristina Strohmaier</a> at the University of Freiburg.</p>
<div class="tag-row">
<span class="tag">Applied Economics</span>
<span class="tag">Public Economics</span>
<span class="tag">Labor Economics</span>
<span class="tag">Economics of Science</span>
</div>
<div class="paper-meta">
<a class="chip chip--doc" href="{{ site.baseurl }}/files/cv.pdf" target="_blank"><i class="fa-solid fa-file-lines" aria-hidden="true"></i>CV (pdf)</a>
<a class="chip" href="mailto:{{ site.author.email }}"><i class="fa-solid fa-envelope" aria-hidden="true"></i>{{ site.author.email }}</a>
<a class="chip" href="https://www.linkedin.com/in/{{ site.author.linkedin }}" target="_blank" rel="noopener noreferrer"><i class="fa-brands fa-linkedin" aria-hidden="true"></i>LinkedIn</a>
</div>
{% comment %} Each entry shows through the last day of its event and is gone from the page on the next build after that. The cutoff is the event's last day as yyyymmdd, compared against the build date in the same form. {% endcomment %}
{% assign today = site.time | date: '%Y%m%d' | plus: 0 %}
{% if today <= 20261128 %}
<div class="hero__news">
<div class="hero__news-state">{% include status.html state="active" label="Upcoming" %}</div>
<div class="hero__news-body">I will participate at the <a href="https://www.i4replication.org/games" target="_blank" rel="noopener noreferrer">Marburg Replication Games</a> &amp; <a href="https://www.uni-marburg.de/en/fb02/research/institutes/macie/news_events/news/workshop-political-economy-replication-on-saturday-november-28-2026" target="_blank" rel="noopener noreferrer">Political Economy Replication Workshop</a> on November 27&ndash;28, 2026.</div>
</div>
{% endif %}
{% if today <= 20261207 %}
<div class="hero__news">
<div class="hero__news-state">{% include status.html state="active" label="Upcoming" %}</div>
<div class="hero__news-body">I will participate at the <a href="https://www.kielinstitut.de/events/seminars-presentations-workshops/how-to-defend-europe-military-economic-and-political-defense/" target="_blank" rel="noopener noreferrer">How to Defend Europe? Military, Economic, and Political Defense</a> workshop in Berlin on December 7, 2026.</div>
</div>
{% endif %}
</div>
</section>

Working Papers
------

<div class="paper">
<dt><strong>Foreign Troops, Local Economies: The Economic Effects of US Withdrawals from Germany (JMP)</strong> </dt>
with <a href="https://jkochems.github.io/" target="_blank" rel="noopener noreferrer">Johannes Kochems</a>
<input class="abstract-switch" type="checkbox" id="abs-troops">
<div class="paper-meta">
<label class="chip chip--abstract" for="abs-troops">Abstract</label>
<a class="chip chip--doc" href="{{ site.baseurl }}/files/dp26023.pdf" target="_blank"><i class="fa-solid fa-file-lines" aria-hidden="true"></i>Discussion paper</a>
</div>
<div class="abstract" style="text-align: justify"> This paper analyzes the local economic impacts of troop deployments. We exploit variation from the historic large-scale US troop withdrawal from Germany triggered by the end of the Cold War, to estimate the effect on local labor markets and public finances. We use administrative data provided by the US Department of Defense to quantify the size of the troop withdrawal at the municipal level. Using a synthetic difference-in-differences estimator, we find negative effects on local labor markets: for each withdrawn US soldier, the number of local jobs decreases by 0.53. The decrease in economic activity results in a reduction of revenues which municipalities balance by lowering their expenditures, while increasing business and property tax multipliers. In individual-level analyses, we document that workers displaced by the closure of a US military base have persistently lower employment rates. Moreover, their daily wages remain around 9.2 percent lower fifteen years after the layoff. The negative impact on labor outcomes is particularly pronounced for women, older workers, and those employed in regions with more unfavorable initial labor market conditions. </div>

<p class="small"><strong>Media Germany:</strong> 
<a href="https://www.handelsblatt.com/politik/deutschland/usa-so-trifft-ein-us-truppenabzug-die-deutsche-wirtschaft/100227818.html" target="_blank" rel="noopener noreferrer">Handelsblatt (1)</a>, 
<a href="https://www.handelsblatt.com/politik/international/usa-us-truppenabzug-koennte-laut-studie-rund-2650-jobs-kosten/100228271.html" target="_blank" rel="noopener noreferrer">(2)</a>, 
<a href="https://www.handelsblatt.com/politik/deutschland/us-rueckzug-so-wirkt-sich-trumps-truppenabzug-auf-deutsche-kommunen-aus/100236373.html" target="_blank" rel="noopener noreferrer">(3)</a>, 
<a href="https://www.zeit.de/wirtschaft/2026-05/us-truppen-deutschland-abzug-wirtschaft-kommunen-arbeitsplaetze-gxe" target="_blank" rel="noopener noreferrer">DIE ZEIT</a>, 
<a href="https://www.sueddeutsche.de/politik/bundesregierung-liveblog-merz-bundeskanzler-verbleib-li.3484192" target="_blank" rel="noopener noreferrer">Süddeutsche Zeitung</a>, 
<a href="https://www.spiegel.de/wirtschaft/deutschland-us-truppenabzug-koennte-tausende-jobs-kosten-a-44bf16c1-8dfa-4a3b-b6c7-f464b092384f?sara_ref=re-so-wa-sh" target="_blank" rel="noopener noreferrer">DER SPIEGEL</a>, 
<a href="https://www.faz.net/aktuell/rhein-main/wirtschaft/amerikanische-truppen-als-wirtschaftskraft-wie-wiesbaden-vom-us-militaer-profitiert-accg-200934022.html" target="_blank" rel="noopener noreferrer">Frankfurter Allgemeine</a>, 
<a href="https://www.welt.de/regionales/baden-wuerttemberg/article6a16bdfa61be973b7ac9e929/studie-jeder-abgezogene-us-soldat-kostet-einen-halben-job.html" target="_blank" rel="noopener noreferrer">DIE WELT</a>, 
<a href="https://www.focus.de/politik/ausland/jeder-us-soldat-kostet-einen-halben-job-trumps-abzugsplan-haette-drastische-folgen-fuer-deutschland_6f23f865-b2cb-4b78-9875-f7b4cc1a80db.html" target="_blank" rel="noopener noreferrer">Focus</a>, 
<a href="https://www.stern.de/gesellschaft/regional/baden-wuerttemberg/us-truppen--studie--jeder-abgezogene-us-soldat-kostet-einen-halben-job-37449110.html" target="_blank" rel="noopener noreferrer">Stern</a>,
<a href="https://www.n-tv.de/der_tag/Studie-Mit-jedem-abgezogenen-US-Soldaten-faellt-im-Umkreis-eine-halbe-Stelle-weg-id30862579.html" target="_blank" rel="noopener noreferrer">ntv</a>,
<a href="https://www.staatsanzeiger.de/nachrichten/wirtschaft/studie-jeder-abgezogene-us-soldat-kostet-einen-halben-job/" target="_blank" rel="noopener noreferrer">Staatsanzeiger BW</a> <br />
<strong>Media International:</strong> 
<a href="https://www.bloomberg.com/news/articles/2026-06-27/trump-s-troop-withdrawal-leaves-germany-s-base-towns-in-limbo" target="_blank" rel="noopener noreferrer">Bloomberg</a>,
<a href="https://www.macon.com/news/nation-world/world/article316301383.html" target="_blank" rel="noopener noreferrer">The Telegraph</a>,
<a href="https://en.ilsole24ore.com/art/us-bases-and-the-local-economy-AJPzqSG?refresh_ce=1" target="_blank" rel="noopener noreferrer">IlSole24Ore</a> <br />
<strong>Podcast:</strong> 
ZEW Wirklich Wirtschaft:
<a href="https://open.spotify.com/episode/3Wf7VlsW5tgBJZNvb1tTQh" target="_blank" rel="noopener noreferrer">Spotify</a>,
<a href="https://podcasts.apple.com/de/podcast/wie-viele-jobs-kostete-der-us-truppenabzug/id1860844609?i=1000775275753" target="_blank" rel="noopener noreferrer">Apple Podcasts</a>
</p>
</div>



<div class="paper">
<dt><strong>Inequality as a Constraint on (Repugnant) Markets</strong></dt>
with <a href="https://paulhild.github.io/" target="_blank" rel="noopener noreferrer">Paul Hild</a>
<input class="abstract-switch" type="checkbox" id="abs-repugnance">
<div class="paper-meta">
<label class="chip chip--abstract" for="abs-repugnance">Abstract</label>
<a class="chip chip--doc" href="{{ site.baseurl }}/files/hild_schmidhaeuser_repugnance.pdf" target="_blank"><i class="fa-solid fa-file-lines" aria-hidden="true"></i>Draft</a>
</div>
<div class="abstract" style="text-align: justify"> <img class="paper-figure" src="{{ site.baseurl }}/images/repugnance_ban.png" alt="Willingness to prevent a transaction by vignette, comparing equality-high, equality-low and inequality treatments" /> When third parties oppose repugnant transactions, legal bans often prevent welfare-improving trades. We provide the first causal evidence that financial inequality between transacting parties drives such opposition. In a pre-registered vignette experiment (N = 1,073), we alter the income levels of buyer and seller across five vignettes describing repugnant transactions. We test the effect in two independent samples (a U.S. sample and a sample drawn from selected European countries) and find that inequality increases willingness to prevent transactions by 21%. The effect goes beyond the effect of low income: opposition rises substantially more when a low-income seller faces a richer buyer than when both parties have equally low incomes. Inequality also affects repugnance norms, suggesting it strengthens the collectively enforced character of repugnance. Moreover, we show that the same market can be contested for opposing reasons depending on the relational context: under equal incomes, high prices increase opposition (coercion); under inequality, low prices increase opposition (exploitation). Our findings suggest that market design addressing socioeconomic asymmetry between parties may reduce resistance to repugnant markets. </div>
</div>

Work in Progress
------

<div class="paper">
<dt><strong>Statistical Significance</strong> {% include status.html state="active" label="Survey running" %}</dt>
with <a href="https://sites.google.com/site/abelbrodeur/" target="_blank" rel="noopener noreferrer">Abel Brodeur</a> and <a href="https://sites.google.com/site/michaelaslotwinski/home" target="_blank" rel="noopener noreferrer">Michaela Slotwinski</a>
</div>
<div class="paper">
<dt><strong>Foreign Troops, Local Politics: The Political Effects of US Withdrawals from Germany</strong> {% include status.html state="active" label="Data work" %}</dt>
with <a href="https://jkochems.github.io/" target="_blank" rel="noopener noreferrer">Johannes Kochems</a>
</div>
<div class="paper">
<dt><strong>Surviving Mass Layoffs</strong> {% include status.html state="active" label="Data work" %}</dt>
with <a href="https://sites.google.com/site/efiadamopoulou/home?authuser=0" target="_blank" rel="noopener noreferrer">Efi Adamopoulou</a> and <a href="https://alexandregnaedinger.weebly.com/" target="_blank" rel="noopener noreferrer">Alexandre Gnaedinger</a>
</div>

Policy Consulting
------

<div class="paper">
<dt><strong>Retirement Planning Using the Digital Pension Overview &ndash; An Empirical Evaluation</strong> {% include status.html state="active" label="Ongoing" %}</dt>
with <a href="https://www.zew.de/en/team/tbk" target="_blank" rel="noopener noreferrer">Tabea Bucher-Koenen</a>, <a href="https://sites.google.com/view/mathiasdolls" target="_blank" rel="noopener noreferrer">Mathias Dolls</a>, <a href="https://www.zew.de/en/team/hsh" target="_blank" rel="noopener noreferrer">Holger Stichnoth</a> and <a href="https://sites.google.com/view/silkeuebelmesser/home" target="_blank" rel="noopener noreferrer">Silke Übelmesser</a>
<div class="paper-meta">
<a class="chip" href="https://www.zew.de/forschung/projekte/altersvorsorgeplanung-mit-der-digitalen-rentenuebersicht-empirische-evaluierung" target="_blank" rel="noopener noreferrer">Project page</a>
</div>
</div>
<div class="paper">
<dt><strong>Micro-simulating VAT and Energy Taxes in ZEW-EviSTA Using the EVS</strong> {% include status.html state="active" label="Ongoing" %}</dt>
with <a href="https://www.zew.de/en/team/mkb" target="_blank" rel="noopener noreferrer">Michael Hebsaker</a> and <a href="https://www.zew.de/en/team/hsh" target="_blank" rel="noopener noreferrer">Holger Stichnoth</a>
<div class="paper-meta">
<a class="chip" href="https://www.zew.de/en/research-at-zew/micro-simulating-vat-and-energy-taxes-in-zew-evista-using-the-evs" target="_blank" rel="noopener noreferrer">Project page</a>
</div>
</div>
<div class="paper">
<dt><strong>Horizon Europe, WeLaR: New Forms of Work and Workers&rsquo; Demand for Security and Stability</strong> {% include status.html state="done" label="2025" %}</dt>
with <a href="https://ibs.org.pl/en/team/zuzanna-kowalik/" target="_blank" rel="noopener noreferrer">Zuzanna Kowalik</a>, <a href="https://ibs.org.pl/en/team/piotr-lewandowski/" target="_blank" rel="noopener noreferrer">Piotr Lewandowski</a>, <a href="https://sites.google.com/view/fabrizio-pompei-website/home-page/" target="_blank" rel="noopener noreferrer">Fabrizio Pompei</a>, <a href="https://ibs.org.pl/en/team/wojciech-szymczak/" target="_blank" rel="noopener noreferrer">Wojciech Szymczak</a> and <a href="https://hiva.kuleuven.be/en/stafflist/00151760" target="_blank" rel="noopener noreferrer">Laurène Thil</a>
<div class="paper-meta">
<a class="chip chip--doc" href="https://projectwelar.eu/wp-content/uploads/2025/07/D7.3_New-forms-of-work-and-workers-demand-for-security-and-stability.pdf" target="_blank" rel="noopener noreferrer"><i class="fa-solid fa-file-lines" aria-hidden="true"></i>Report</a>
<a class="chip" href="https://www.zew.de/en/research-at-zew/projects/horizon-europe-welfare-systems-and-labour-market-policies-for-economic-and-social-resilience-in-europe" target="_blank" rel="noopener noreferrer">Project page</a>
<a class="chip" href="https://projectwelar.eu/new-welar-study-platform-workers-reluctant-to-trade-earnings-for-benefits/" target="_blank" rel="noopener noreferrer">Press release</a>
</div>
</div>
<div class="paper">
<dt><strong>Quantification of a Basic Child Allowance</strong> {% include status.html state="done" label="2023" %}</dt>
with <a href="https://www.ifo.de/en/bloemer-m" target="_blank" rel="noopener noreferrer">Maximilian Blömer</a>, <a href="https://www.iza.org/person/273/holger-bonin" target="_blank" rel="noopener noreferrer">Holger Bonin</a>, <a href="https://www.wiwi.uni-bonn.de/gaudecker/" target="_blank" rel="noopener noreferrer">Hans-Martin von Gaudecker</a>, <a href="https://www.zew.de/en/team/mkb" target="_blank" rel="noopener noreferrer">Michael Hebsaker</a>, <a href="https://www.zew.de/en/team/tkz" target="_blank" rel="noopener noreferrer">Tobias Kreuz</a>, <a href="https://www.ifo.de/en/peichl-a" target="_blank" rel="noopener noreferrer">Andreas Peichl</a>, <a href="https://www.ifo.de/en/ritter-t" target="_blank" rel="noopener noreferrer">Tamara Ritter</a>, <a href="https://www.zew.de/en/team/hsh" target="_blank" rel="noopener noreferrer">Holger Stichnoth</a> and <a href="https://christian-zimpelmann.eu/" target="_blank" rel="noopener noreferrer">Christian Zimpelmann</a>
<div class="paper-meta">
<a class="chip" href="https://www.zew.de/en/research-at-zew/quantification-of-a-basic-child-allowance" target="_blank" rel="noopener noreferrer">Project page</a>
</div>
<p class="small"><strong>Media (selected):</strong> <a href="https://www.zeit.de/2024/17/kindergrundsicherung-kritik-kinderarmut-buergergeld-sozialleistungen" target="_blank" rel="noopener noreferrer">DIE ZEIT</a>, <a href="https://www.faz.net/aktuell/wirtschaft/kindergrundsicherung-wenn-arbeit-sich-weniger-lohnt-19630937.html" target="_blank" rel="noopener noreferrer">Frankfurter Allgemeine Zeitung</a>, <a href="https://www.spiegel.de/politik/kindergrundsicherung-streit-die-gruenen-muessen-um-ihr-projekt-fuerchten-a-cc182b80-71e0-4203-93d3-32b1d72f551c" target="_blank" rel="noopener noreferrer">DER SPIEGEL</a>, <a href="https://www.focus.de/finanzen/widerlegte-argumente-laengst-geklaerte-punkte-kindergrundsicherung-selbst-12-milliarden-euro-reichen-laut-experten-nicht_id_198176983.html" target="_blank" rel="noopener noreferrer">Focus</a>, <a href="https://www.berliner-zeitung.de/politik-gesellschaft/bundeshaushalt-finanzen-neuer-ampel-zoff-droht-erst-heizungsgesetz-jetzt-kindergrundsicherung-li.365623" target="_blank" rel="noopener noreferrer">Berliner Zeitung</a></p>
</div>
<div class="paper">
<dt><strong>Scientific Analyses of Bavarian Family Policies</strong> {% include status.html state="done" label="2022" %}</dt>
with <a href="https://www.zew.de/en/team/fbu" target="_blank" rel="noopener noreferrer">Florian Buhlmann</a>, <a href="https://www.zew.de/en/team/mkb" target="_blank" rel="noopener noreferrer">Michael Hebsaker</a>, <a href="https://www.zew.de/en/team/tkz" target="_blank" rel="noopener noreferrer">Tobias Kreuz</a>, <a href="https://lukasriedel.gitlab.io/" target="_blank" rel="noopener noreferrer">Lukas Riedel</a> and <a href="https://www.zew.de/en/team/hsh" target="_blank" rel="noopener noreferrer">Holger Stichnoth</a>
<div class="paper-meta">
<a class="chip chip--doc" href="https://www.zew.de/publikationen/wissenschaftliche-analysen-von-bayerischen-familienleistungen" target="_blank" rel="noopener noreferrer"><i class="fa-solid fa-file-lines" aria-hidden="true"></i>Report</a>
<a class="chip" href="https://www.zew.de/en/research-at-zew/scientific-analyses-of-bavarian-family-policies" target="_blank" rel="noopener noreferrer">Project page</a>
</div>
<p class="small"><strong>Media:</strong> <a href="https://www.sueddeutsche.de/bayern/bayerisches-familiengeld-kinder-wirkung-kritik-soeder-lux.Fss9QwZe7Mrty2g2mHCnRB?reduced=true" target="_blank" rel="noopener noreferrer">Süddeutsche Zeitung</a> &middot; <strong>Press releases:</strong> <a href="https://www.gruene-fraktion-bayern.de/themen/kinder-jugend-generationen/studie-zum-bayerischen-familiengeld-gerecht-geht-anders/" target="_blank" rel="noopener noreferrer">Green Party</a>, <a href="https://www.zew.de/das-zew/aktuelles/bayerisches-familiengeld-nicht-zielgenau" target="_blank" rel="noopener noreferrer">ZEW</a></p>
</div>
<div class="paper">
<dt><strong>ZEW-EviSTA: A Microsimulation Model of the German Tax and Transfer System</strong> {% include status.html state="done" label="2022" %}</dt>
with <a href="https://www.zew.de/en/team/fbu" target="_blank" rel="noopener noreferrer">Florian Buhlmann</a>, <a href="https://www.zew.de/en/team/mkb" target="_blank" rel="noopener noreferrer">Michael Hebsaker</a>, <a href="https://www.zew.de/en/team/tkz" target="_blank" rel="noopener noreferrer">Tobias Kreuz</a>, <a href="https://sites.google.com/view/siegloch/" target="_blank" rel="noopener noreferrer">Sebastian Siegloch</a> and <a href="https://www.zew.de/en/team/hsh" target="_blank" rel="noopener noreferrer">Holger Stichnoth</a>
<input class="abstract-switch" type="checkbox" id="abs-evista">
<div class="paper-meta">
<label class="chip chip--abstract" for="abs-evista">Abstract</label>
<a class="chip chip--doc" href="https://ftp.zew.de/pub/zew-docs/dp/dp22026.pdf" target="_blank" rel="noopener noreferrer"><i class="fa-solid fa-file-lines" aria-hidden="true"></i>Discussion paper</a>
<a class="chip" href="https://www.zew.de/en/zew-evista" target="_blank" rel="noopener noreferrer">Project page</a>
</div>
<div class="abstract" style="text-align: justify"> This article describes ZEW-EviSTA, the microsimulation model developed and used at ZEW - Centre for European Economic Research in Mannheim. The model simulates the German tax and transfer system using household micro level data. By estimating fiscal effects, labor market outcomes as well as distributional impacts the model allows for a comprehensive ex ante analysis of reform proposals. Heterogeneity analyses targeting specific subgroups of the population are feasible, too. The present article describes which data sources are used for the simulation, how key features of the German tax and transfer system are implemented, which simulation methods are employed to analyze policy changes and how the model is validated against official statistics. Moreover, by providing examples of the outputs which ZEW-EviSTA generates the paper gives an idea of the questions that can be answered using the model. </div>
</div>

