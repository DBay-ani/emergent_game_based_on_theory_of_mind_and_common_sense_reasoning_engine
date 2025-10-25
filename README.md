<!DOCTYPE html>
<html>
<h1>Preamble</h1>

<h2> High-Level Description</h2>
<div>
This "README.md" file contains description and references expanding on the following high-level idea:
<p>
The use of a semantic-web-based common-sense knowledge and reasoning engine — specifically <a href="">Scone</a> — for use in agents that are part of a
Dwarf-fortress-like game; ideally, the strengths of the the former technology would be well leveraged in the emergent story-telling process of the latter.
</p>
Content below - after <a href="#00caeca2-6c39-4096-bace-8ac4eca7eb78">the horizontal dividing line at the start of the next section</a> (\<hr\/> in html) - provides additional detail; it is a redacted version of an email I (<a href="https://orcid.org/0000-0001-5811-6792">D Bayani</a>) composed providing description and relevant pointers. Redactions or edits compared the original text ("original" as would be read in the email or conveyed in the html representing the email in question) are represented as enclosed on the left by "[=" and on the right by "=]". The reason from the used of "=" in these delimiters as opposed to just square brackets is to distinguish these modifications from occurrences of square brackets that occur in the original text.


<h2>Metadata Regarding Unredacted Content</h2>
<details>
<summary>
For record, the following is metadata pertaining to the original, unredacted content; this is provided so that, if questions about them ever emerge which require reference to the unredacted version, all parties can be confident that the material presented corresponds to original/older material and not adulterated to suit the ends of the circumstances.
</summary>
<ol>
<li id="6d1228c5-2696-4628-a133-ac0fe06d436f">An html webpage resulting from saving an email with descriptions including and expanding on  <a href="#00caeca2-6c39-4096-bace-8ac4eca7eb78">the content represented below (modulo the content that would have occurred in the spaces indicated by "[=...=]")</a> (includes scripts and webpage bookkeeping and/or formatting content within the file):
size: 3181847 bytes, sha512 checksum: cc0d4065c8e339879f6928d5e7333d94a4d8b35f1f7e5f74daa80cc224db4923d8462057e40c6e25822a6748b01acda3260aeb9ceea0156010e10f2543ea0891
</li>
<li>The non-redacted version of <a href="#00caeca2-6c39-4096-bace-8ac4eca7eb78">the content represented below (modulo the content that would have occurred in the spaces indicated by "[=...=]")</a>, as derived from the webpage mentioned in <a href="#6d1228c5-2696-4628-a133-ac0fe06d436f">the
preceding bullet-point</a> after removing scripting elements and most formatting/ bookkeeping elements within the file in question:
size: 39316 bytes, sha512 checksum: cc0d4065c8e339879f6928d5e7333d94a4d8b35f1f7e5f74daa80cc224db4923d8462057e40c6e25822a6748b01acda3260aeb9ceea0156010e10f2543ea0891
</li>
</ol>
</details>

<h2>Submodules of this Repository</h2>

<ul>
<li><a href="https://github.com/sfahlman/scone">Scone</a>: a reasoning and knowledge representation system designed with the goal of facilitating common-sense-style reasoning at scale</li>
<li><a href="https://github.com/james-owen-ryan/talktown">Talk of the Town</a>: a social simulation game based around interactions among characters within a town, including simulation of knowledge propagation and mental states among non-playable characters.</li>
</ul>

As a general reminder, for Git repositories that include submodules, you will likely need to use the flag `--recurse-submodules`  along with the
`git clone` command in order to achieve the aims you had in mind (e.g., fetching a copy of the submodule's content at the same time as the top-level repo's content).


</div>
<h1> Description with Further Details Begins Below</h1>
<hr id="00caeca2-6c39-4096-bace-8ac4eca7eb78"/>

  <div>
    <p><br>
    </p>
    <div><br>
      <br>
      <table cellpadding="0" cellspacing="0" border="0">
        <tbody>
          <tr>
            <th valign="BASELINE" align="RIGHT" nowrap="nowrap">Subject:
            </th>
            <td>Re: Some Pointers Following Our Discussion</td>
          </tr>
          <tr>
            <th valign="BASELINE" align="RIGHT" nowrap="nowrap">Date: </th>
            <td>Sun, 2 Apr 2023 09:33:22 -0700</td>
          </tr>
          <tr>
            <th valign="BASELINE" align="RIGHT" nowrap="nowrap">From: </th>
            <td>D Bayani <a href="mailto:[=REDACTED=]" >&lt;[=REDACTED=]&gt;</a></td>
          </tr>
          <tr>
            <th valign="BASELINE" align="RIGHT" nowrap="nowrap">To: </th>
            <td>[=REDACTED=] <a href="mailto:[=REDACTED=]" >&lt;[=REDACTED=]&gt;</a></td>
          </tr>
        </tbody>
      </table>
      <br>
      <br>
      <div dir="ltr">
        <div dir="ltr">[=Greeting=]-<br>
          <br>
          <div>&nbsp;&nbsp;&nbsp; I'm structuring this email to attempt to get the
            pointers to you with a bit of surrounding context while
            trying to avoid the temptation of delving into amateurish,
            wince-inducing essays spelling out a perspective about where
            items fall in the landscape of AI. Under that aim, I hope
            one would be willing to interpret words, well, <span>charitably</span>.
            Though I will try to recap the motivation, overall the
            spirit and intent babbled about in our chat Tuesday should
            reign over the content presented.</div>
          <br>
          <div>&nbsp;&nbsp;&nbsp; [=REDACTED=]</div>
          <div><br>
          </div>
          &nbsp;&nbsp;&nbsp; So with that, and prepping one's patience, onward.<br>
          <br>
          <div><b><i><u>As a brief recap of the setup from the
                  perspective of showcasing and attracting resources: <br>
                </u></i></b></div>
          <div><b><i><u><br>
                </u></i></b></div>
          &nbsp;&nbsp;&nbsp; [=REDACTED=] There are
          some electronic games that might benefit from Scone's
          strengths and which have a level of sophistication that makes
          them potentially interesting (that's a dangerous word,
          "interesting"...). Furthermore, it seems there are at least a
          few game development undertakings that could benefit from
          using previous works instead of their own home-brewed, ad hoc
          reinventions, a fact that may provide opportunity to [=leverage=]
          certain technology. Particular sects of game developer have a
          reputation [=REDACTED=] of being passionate, creative
          people who like to pick up neat ideas and try to work them
          into games. As far as I'm aware, this is neither a community
          nor setting which has [=considered Scone or which is has been explicitly 
          demonstrated to=]. [=This community often has needs, wants, and biases
          that are different than contemporary "AI" communities (referring
          to leanings against explicit knowledge representation schemes in
          a number of modern AI circles) =]
          <br>
          <br>
          &nbsp;&nbsp;&nbsp; [=REDACTED=]&nbsp; A still greater flight of fancy: Scone would be
          adopted as a common engine for certain varieties of game, held
          equally in mind with other main-stays [=REDACTED=]<br>
          <div><br>
          </div>
          <div>&nbsp;&nbsp;&nbsp; I'll provide the pointers next, followed by a brief
            disclaimer recognizing a few grimace-worthy aspects of this
            proposal. The latter is what I have tried to avoid becoming
            an essay. </div>
          <br>
          <i><u><b>Now, the pointers:</b></u></i><br>
          <div><br>
          </div>
          <div>&nbsp;&nbsp;&nbsp; The game I mentioned is Dwarf-fortress: <br>
          </div>
          <div>&nbsp; &nbsp; &nbsp; &nbsp;&nbsp;<a href="https://www.youtube.com/watch?v=VAhHkJQ3KgY"  > Video: Interview
              with Creator and Related Clips</a></div>
          Should time permit, I'd suggest watching the whole thing to
          get necessary context and sense of scale. That said, the bit
          that came to mind as a potential nice fit for Scone,
          hypothetically speaking, is around 14 minutes in. Another
          section from minute 18 to minute 20 has tid-bits of interest. [= The material
          talks about difficulties implementing theories of mind in agents within the 
          game.=] &nbsp;
          My intuition is that &nbsp;the models underlying dwarfs' "mental
          activity" have a good likely of being fairly simple. However,
          I don't know, the project is closed-source. In general, for
          this reference and others below, there is a lot that should be
          treated with healthy skepticism; particularly cynical takes
          recall all the ways people can fudge these sort of things and
          humans' tendency to project more into this stuff than is
          actually present (ELIZA, yada, yada).&nbsp; On the other side of
          the fulcrum, Dwarf-fortress worlds do seem to have [=non-trivially=]
          interesting behavior when taken in joint over the agents and
          environment, etc. This variety of game has been categorized as
          "emergent gameplay" by some, [=an intriguing title=], albeit
          &nbsp;one detractors might [=take issue with for implied grandiosity of sophistication=].
          [=REDACTED=]<br>
          <br>
          &nbsp;&nbsp;&nbsp; The Wikipedia page is worth a read:<br>
          <a href="https://en.wikipedia.org/wiki/Dwarf_Fortress" >https://en.wikipedia.org/wiki/<wbr>Dwarf_Fortress</a><br>
          There is a game-specific wiki-site that provides more details
          [ <a href="https://dwarffortresswiki.org/index.php/Dwarf/raw"  >example page</a> ] and
          a whole site where people put up the stories dwarf-fortress
          generates, after receiving a human's touch-up of the language
          [ <a href="https://dfstories.com/start-here/" >the start-here page</a> ]. 
          Stackoverflow apparently has <a href="https://stackoverflow.blog/2021/12/31/700000-lines-of-code-20-years-and-one-developer-how-dwarf-fortress-is-built/"  >a written interview</a>
          as well.<br>
          <br>
          &nbsp;&nbsp;&nbsp; Hampering development in this direction, if one were to
          investigate it further, is the fact that Dwarf-fortress is
          closed source. It turns out the two-person team that spent 20
          years developing a free game needed to hold onto something.
          Who'da guessed. That notwithstanding, apparently there is a
          community of mods for it; I am not sure how deep modifications
          go, nor how much they fly in the face of licenses, nor even
          what they tend to do.<br>
          <br>
          &nbsp;&nbsp;&nbsp; When I dug around before, I came across at least one
          alternative project that similarly could benefit from using
          Scone and which is open-source:<br>
          &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; <a href="https://github.com/james-owen-ryan/talktown" >Github, The Talktown
            Project</a><br>
          [=REDACTED=], the code lacks an obvious license, as highlighted
          in <a href="https://github.com/james-owen-ryan/talktown/issues/2"  >an issue</a>. Still,
          its a start. The forks could be a source worthy of a glance,
          as is the file called "<a href="https://github.com/james-owen-ryan/talktown/blob/master/academic_sources.txt"  >academic_sources.txt</a>".<br>
          <br>
          &nbsp;&nbsp;&nbsp; A game called "Prom Week" has come up several times as a
          noteworthy social simulation. I've heard it mentioned in
          passing, but to be honest, I did not get to dig into it much:<br>
          &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; <a href="https://promweek.soe.ucsc.edu/"  >https://promweek.soe.ucsc.edu/</a><br>
          A little digging now brings up a couple papers at AAAI
          referencing it (<a href="https://scholar.google.com/scholar?hl=en&q=game+%22prom+week%22"  >Google scholar</a>),
          including this one for the engine underlying it:<br>
          &nbsp;&nbsp;&nbsp; <a href="https://ojs.aaai.org/index.php/AIIDE/article/view/12454"  >Comme il Faut: A
            System for Authoring Playable Social Models </a><br>
          The abstract:<br>
          <blockquote style="margin:0px 0px 0px 0.8ex;border-left:1px solid rgb(204,204,204);padding-left:1ex">Authoring
            interactive stories where the player is afforded a wide
            range of social interactions results in a very large space
            of possible social and story situations. The amount of
            effort required to individually author for each of these
            circumstances can quickly become intractable. The social AI
            system Comme il Faut (CiF) aims to reduce the burden on the
            author by providing a playable model of social interaction
            where the author provides reusable and recombinable
            representations of social norms and social interactions.
            Motivated through examples from an in-development video
            game, Prom Week, this paper provides a detailed description
            of the structures with which CiF represents social knowledge
            and how this knowledge is employed to simulate social
            interactions between characters. <br>
          </blockquote>
          <br>
          &nbsp;&nbsp;&nbsp;&nbsp; In addition to the specific outings I pointed to above
          that perhaps should consider a Scone-like system to underlie
          agents' faculties, I had mentioned in our conversation various
          talks in contemporary, &nbsp;big-name game development conferences
          that seem to be doing quite a bit of [=REDACTED=] reinventing or try
          to [=get by=] with simple stuff. Not all, but it feels like
          enough to take notice. The following links have a mix that
          lightly hit on this, others that hit on topics higher in the
          email, and bits that might just be of general interest.&nbsp; What
          follows are mostly videos of talks from GDC, a major game
          conference; the site housing the media should suggest related
          content if you find the talks of interest. <br>
          <br>
          <div>&nbsp;&nbsp;&nbsp; If you want to get a quick overview of the content,
            you can click the "..." under the video and hit "show
            transcript" [=This might only be viewable on the non-mobile version
            of the site.=]</div>
          <div><a href="https://www.youtube.com/watch?v=tAbBID3N64A"  ><br>
            </a></div>
          <div><a href="https://www.youtube.com/watch?v=tAbBID3N64A"  >AI-Driven &nbsp;Dynamic
              Dialog through Fuzzy Pattern Matching</a><br>
          </div>
          <div>
            <ul>
              <li>Sounds like there should be prior work for all that he
                spoke about - [=REDACTED=]
                community potentially under-aware of mature works in
                knowledge representation and sibling interests. While
                well-studied techniques could be better utilized here,
                it is not at all to say they'd be used in a way that
                leverages the full suit of abilities. Like putting a V-8
                engine in a walking lawn mower [=REDACTED=]; maybe
                one day they'll [=REDACTED=] update the
                mower around the engine to be one you can ride on. Right
                now the mower [=has a small and... curious... engine=]. Maybe
                that had to be done to keep the weight down for
                transport [=(e.g., maybe this is done in light of 
                resource constraints - both compute and development related-
                while being sufficient for initially conceptualized needs
                ... albeit with fewer future avenues easily accessible than if something more powerful was able to get working within acceptable constraints =], but golly it raises an eyebrow.</li>
              <li>In my old notes on this video, I have written
                "relevant for all the default reasoning and exception
                handling mentioned....". Eh. My old note doesn't say
                whether it did those well or in a versatile manner.</li>
            </ul>
            <div><a href="https://www.youtube.com/watch?v=Z6oZnDIgio4"  >Knowledge is
                Power: An Overview of Knowledge Representation in Game
                AI</a></div>
          </div>
          <div><br>
          </div>
          <div><a href="https://www.youtube.com/watch?v=YjuOSgPdtS0"  >Emergent
              Storytelling Techniques in The Sims</a></div>
          <div>
            <ul>
              <li>more on the "emergent storytelling" spectrum and
                social simulations; questionable bits on tricks pulled.</li>
            </ul>
          </div>
          <div><a href="https://www.youtube.com/watch?v=IvK0ZlNoxjw"  >Nuts and Bolts :
              Modular AI from the Ground Up</a></div>
          <div><br>
          </div>
          <div><a href="https://www.youtube.com/watch?v=bCJw4hQkPj4"  >How Event[=0=] Works</a></div>
          <div>
            <ul>
              <li>If memory serves, the mechanics sound like they could
                be at home in [=older style of text-based game (mention was made of
                Colossal Cave Adventure and Winograd's SHRDLU in the original text)=]. Speculation
                on [=level of actual=] sophistication and tolerance for illusion
                suspended for a moment, we see a community that welcomes
                the flavor of technique. <br>
              </li>
            </ul>
            <div><a href="https://www.youtube.com/watch?v=WumyfLEa6bU"  >Practical
                Procedural Generation for Everyone</a></div>
            <div><br>
            </div>
            <div>&nbsp;&nbsp;&nbsp; Another tool that passed on radar at some point is
              Inklewriter and the related Inkle:<br>
              <div style="margin-left:40px"><a href="https://github.com/inkle/ink" >https://github.com/inkle/ink</a><br>
                <a href="https://www.inklestudios.com/inklewriter/"  >https://www.inklestudios.com/<wbr>inklewriter/</a><br>
              </div>
              The main takeaway is that there is an audience that finds
              a backend tool like this worthwhile. On cursory glance
              (since I neglected to write more comments on it at the
              time), I am left with questions over [=possible prior work
              that does similar=], but scrolling through the <a href="https://github.com/inkle/ink/blob/master/Documentation/WritingWithInk.md"  >full tutorial</a>
              and not having done a formal literature review to firmly
              ground comparisons, [=I will not peddle such speculation/scrutiny without
              stronger backing=]. In fairness, it is a space where
              many distinct tools are likely to come across as similar
              to a casual [=and under-informed=] observer (comparable: "hey, all imperative
              programming languages are the same, right?").</div>
          </div>
          <div><br>
            <u>A couple pointers to resources [=REDACTED=]:</u><br>
            <br>
            &nbsp;&nbsp;&nbsp; [=REDACTED=]&nbsp;</div>
          <div><br>
          </div>
          <div><br>
          </div>
          <div>
            <div><u>Other things, not related to electronic games, that
                I'd like to mention here as potentially useful [=REDACTED=]
                going forward:</u><br>
              <br>
              &nbsp;&nbsp;&nbsp; Cython (yep, Python with a C in front)<br>
              <ul>
                <li>I mentioned this in our chat, in reference to the
                  topic of moving Scone to another language.<br>
                </li>
                <li>I've used this before and had a pretty good
                  experience fitting C and C++ into Python.
                  Additionally, if memory serves, with a little extra
                  syntax you can write code that is basically in simple
                  Python that gets compiled into C. So some good stuff.
                  Most often for my work of late, though, Numpy's
                  backend is more than enough.</li>
                <li>Icing on the cake is that Cython lets you dump
                  Python to C. When I heard about that prior to trying
                  it, there was a claim that despite a lot of
                  boilerplate, the result's core was digestible. When I
                  tried it, [=the results, in my eyes, did not reach that level of cleanliness for the item I was working on=]. Your mileage may vary for that feature,
                  I guess. </li>
                <li>A key tip overall when using this tool is to make
                  sure you're using C-based values in C code and not
                  accidentally Python objects that require calling into
                  the Python library to operate on. The prototypical
                  example here is integer manipulation.<br>
                </li>
              </ul>
            </div>
            <div>&nbsp;&nbsp;&nbsp; Docker [=REDACTED=]<br>
              <ul>
                <li>Could assist a tiny, tiny bit in minimizing the
                  barriers of entry for those new to Scone.</li>
                <li>Docker is kind of like Make, but able to set up a
                  few more pieces of foundation within a lightweight
                  alternative to a virtual environment.</li>
                <li>It can be inherently annoying to robustly set up for
                  sophisticated settings. </li>
                <li>Complex cases notwithstanding, overall it is in the
                  realm of something a typical developer should be able
                  to straightforwardly do in an easily bounded
                  timeframe. For Scone, especially if Common Lisp is
                  bundled with it locally in a tar.gzip file, I think it
                  would be easily achieved.</li>
              </ul>
              <div><b><u><font size="2"><i>With the pointers done, it's
                        time for the disclaimer:</i></font></u></b><br>
                <br>
                [=REDACTED=]
                <br>
                &nbsp;&nbsp; Supposedly (in current, popular wisdom) one of the
                big lessons coming out of prior generations of work is
                that block-world-esque settings are a poor testing
                ground to evaluate AI - a take-away often mentioned in
                the same breadth with brittleness, scalability of
                inference, bottlenecks to &nbsp;knowledge insertion and so
                forth.&nbsp; [=REDACTED=] Scone [=REDACTED=] tries to get around certain
                issues. There are more than a few points that come to
                mind in an attempt to put &nbsp;that in sensible perspective:
                [=REDACTED=] simulation, for example in modern RL; on the
                philosophical end, brains in vat, whether assuming good
                simulation is available just begs the question of hard
                AI, and whether understanding requires embodiment;
                various miscellanea like sim-to-real as a major check in
                robotics development and prior work in cognitive AI
                using multi-agent simulation. There is well deserved
                room to greet with a grumble the central notions floated
                in this email.<br>
                <br>
                &nbsp;&nbsp; [=REDACTED=]
                <br>
                &nbsp;&nbsp; I wanted to provide this note in passing so to show
                one has at least minimal awareness of reasons to &nbsp;be
                uneasy ("awareness" meant like like not needing to be a
                medical doctor to be aware that drinking bleach is bad
                for health). Spelling those passing remarks out with a
                degree of nuance I'd prefer would be an undertaking best
                put somewhere else; emailing a manifesto's worth of bull
                rarely works out well.<br>
              </div>
              <div><br>
              </div>
              <div><b><u><i>To give a little background about the
                      timeline of my consideration for this [=use=]
                      of Scone:</i></u></b><br>
                <br>
                &nbsp;&nbsp;&nbsp; I believe it was roughly 1.5 to two years ago that I
                first considered this topic in the&nbsp; lens discussed in
                this message, sparked by the comments at the 14 minute
                mark of the &nbsp;first video and the surrounding context
                [=REDACTED=].
                Certainly thoughts of simulated interactions between two
                Scone-backed agents came up years before (for me, and
                probably others independently, though I don't recall
                evidence of the second) - but as ideas missing pieces,
                aims, and so forth compared to what is laid out above.<br>
                &nbsp;<br>
                &nbsp;&nbsp;&nbsp; The idea stayed mostly in the back of my mind, but
                at some point close to the 1.5 year mark, I tried to
                compile a few thoughts and sources I had relating to the
                topic, [=REDACTED=]. Unfortunately, not long after I
                started, I entered a phase of transitioning between
                life-circumstances and needed to get other work rapidly
                in order. Since that time, several projects and related
                todos have sat on my shelf, this among them.&nbsp; Checking
                for references I had outside the cleanly gathered bit I
                had from back then is what I meant in the prior email as
                things I needed to "dig up".<br>
                <br>
                [=REDACTED=]
              </div>
              <div><br>
              </div>
              <div><b><i><u>Closing,</u></i></b><br>
              </div>
              <div><br>
              </div>
              <div>[=REDACTED=]
              </div>
              <div>&nbsp;&nbsp;&nbsp; -Regards,</div>
              <div>&nbsp;&nbsp;&nbsp; D Bayani<br>
              </div>
              <div><br>
                P.S. :<br>
                A sentence that was in my drafts of this email, but
                ultimately was cut from the main through-line, a more
                narrow quip being mixed-in instead. I include it here
                since it is pertinent to examinations like those in this
                message.<br>
              </div>
              <blockquote style="margin:0px 0px 0px 0.8ex;border-left:1px solid rgb(204,204,204);padding-left:1ex">
                <div>There are spaces imbetween the stars where someone
                  unfamiliar with the topics who casually looks at these
                  things might think XYZ has basically been done before
                  because there is something sorta-kinda like it, while
                  domain experts (plural since they differ based on
                  their home constellation) might say nothing like XYZ
                  currently exists. Unicorns basically exist, I mean,
                  rhinos, right?<br>
                </div>
              </blockquote>
              <div><br>
              </div>
              <div>P.P.S.:</div>
              <div>This email could stand another round of revision. I
                wanted to keep its delivery timely, however. <div></div><div><br>
              </div></div><div>
            </div></div><div>
          </div></div><div>
        </div></div><div>
        <br>
      </div></div><div>
    </div></div><div>
  </div></div>

</html>
