<script setup lang="ts">
import { ref, computed } from "vue";
import { Badge } from "@/components/ui/badge";
import { Button } from "@/components/ui/button";
import { X, ExternalLink, Sparkles, Clock } from "lucide-vue-next";

interface AgendaSession {
  title: string;
  blurb?: string;
  tag?: string;
  description?: string;
}

interface AgendaBlockRaw {
  start: string;
  duration: number;
  sessions: AgendaSession[];
}

interface AgendaDayRaw {
  id: string;
  shortLabel: string;
  dateLabel: string;
  heading: string;
  allDay?: AgendaSession[];
  blocks: AgendaBlockRaw[];
}

const agendaData: AgendaDayRaw[] = [
  {
    id: "day1",
    shortLabel: "Day 1",
    dateLabel: "Sept 20",
    heading: "Arrival & Welcome",
    allDay: [
      {
        title: "National Tour",
        blurb: "Explore Costa Rica with fellow delegates before the program starts.",
        tag: "Optional · cost covered by participant",
        description:
          "IEEE regional events aren't just about the technical sessions — they're about the people you meet along the way. Before CLASYPCS officially kicks off, take a free day to explore Costa Rica with fellow delegates who are already starting to arrive. It's self-organized and optional, but it's often where the first real friendships of the week begin.",
      },
    ],
    blocks: [
      {
        start: "3:00 PM",
        duration: 180,
        sessions: [
          {
            title: "Hotel Check-in",
            blurb: "Settle in and get ready for the days ahead.",
            description:
              "With delegations arriving from all over LATAM, check-in gives everyone time to settle into their rooms, unpack, and shake off the travel before the week gets going. Grab your key, meet your roommates, and get ready — the Welcome Cocktail is just a few hours away.",
          },
        ],
      },
      {
        start: "6:00 PM",
        duration: 60,
        sessions: [
          {
            title: "Get to Know",
            blurb: "Casual icebreakers to meet fellow delegates before dinner.",
          },
        ],
      },
      {
        start: "7:00 PM",
        duration: 120,
        sessions: [
          {
            title: "Welcome Cocktail",
            blurb: "First toast and networking with speakers, staff, and delegations.",
            tag: "Local food · paid by attendees",
            description:
              "The night CLASYPCS truly begins. Organizers, honorary speakers, and delegates from across the region share a toast and a few opening words before mingling over local food. It's the first real chance to put faces to names — start those conversations now, because you'll be seeing these people all week.",
          },
        ],
      },
    ],
  },
  {
    id: "day2",
    shortLabel: "Day 2",
    dateLabel: "Sept 21",
    heading: "CLASYPCS Main Day",
    blocks: [
      {
        start: "7:30 AM",
        duration: 30,
        sessions: [{ title: "CLASYPCS Registration", blurb: "Badge pickup and check-in." }],
      },
      {
        start: "8:00 AM",
        duration: 30,
        sessions: [
          {
            title: "CLASYPCS Opening Ceremony",
            blurb: "Meet the organizing committee and learn what's ahead over the next three days.",
            tag: "Team & staff presentation",
            description:
              "The organizing committee, staff, and IEEE R9 leadership step up to officially open the event, share what's ahead over the next three days, and make sure you know exactly who to go to if you need anything. Expect a warm welcome, a nod to this year's sponsors, and introductions to the people who made CLASYPCS 2026 happen.",
          },
        ],
      },
      {
        start: "8:30 AM",
        duration: 60,
        sessions: [
          {
            title: "IEEE-CS Training",
            blurb: "Lightning talks on IEEE-CS's structure, SYP track, and funding opportunities.",
            tag: "Tracks: SYP · Funding (Eric)",
            description:
              "LATAM has historically had one of the lowest participation rates in IEEE Computer Society's formal structures — this session is designed to change that. Through fast-paced lightning talks, you'll learn what IEEE-CS actually is, how it's organized, and where the SYP track and funding opportunities (hosted by Eric) fit in. Come with questions — this is the crash course most LATAM members never got.",
          },
        ],
      },
      {
        start: "9:30 AM",
        duration: 30,
        sessions: [{ title: "Coffee Break", blurb: "Recharge and network informally.", tag: "Break" }],
      },
      {
        start: "10:00 AM",
        duration: 60,
        sessions: [
          {
            title: "Workshop 1 — Applying for Grants in CS",
            blurb: "Learn the step-by-step process to apply for IEEE-CS grants, including underused funds most LATAM applicants overlook.",
            description:
              "Grants exist specifically to fund student and young-professional projects in Computer Science — but almost no one from LATAM applies, mostly because nobody explains how. This hands-on workshop walks you through the entire process, from finding the right call to defending your proposal, and spotlights the grants that go unclaimed every year simply because the region doesn't know they exist. You'll leave with a real, guided draft of your own proposal.",
          },
          {
            title: "Workshop 2 — Designing a CS Activity",
            blurb: "Learn to design chapter activities by tapping IEEE-CS's speaker programs, funding, and cross-society network.",
            description:
              "Every activity you plan for your chapter can go further than you think — if you know how to use IEEE Computer Society's full network. This workshop shows you how to bring in funded speakers, tap into available grants, and team up with other IEEE societies, so your local initiatives end up bigger and better resourced than you'd ever manage alone.",
          },
          {
            title: "Mentors Training",
            blurb: "Mentors align on a shared methodology before meeting their mentees.",
            description:
              "Before mentors meet their mentees, they need to be speaking the same language. This session aligns every mentor around a shared methodology, expectations, and best practices — so that every mentoring conversation this week, from the first session to the last, actually moves the needle for the person on the other side.",
          },
        ],
      },
      {
        start: "11:00 AM",
        duration: 60,
        sessions: [
          {
            title: "R9 CS Chapter's Showcase",
            blurb: "See real project highlights and lessons learned from Region 9 chapters.",
            description:
              "Region 9's Computer Society chapters rarely get a stage to show each other what they've built — this is that stage. Chapters take turns presenting their projects, wins, and hard-earned lessons, so you walk away with ideas worth stealing (and maybe some recognition for what your own chapter is already doing right).",
          },
          {
            title: "Mentoring — Session 1",
            blurb: "First 1:1 conversation to set expectations with your mentor.",
            description:
              "Your first sit-down with your assigned mentor — a small-group or 1:1 conversation to break the ice, set expectations, and figure out what you actually want to get out of the mentoring relationship over the rest of the event.",
          },
        ],
      },
      {
        start: "12:00 PM",
        duration: 60,
        sessions: [{ title: "Lunch", tag: "Meal" }],
      },
      {
        start: "1:00 PM",
        duration: 60,
        sessions: [
          {
            title: "Local Activity — Coffee Workshop",
            blurb: "Taste and learn about Costa Rican coffee — process, tradition, and culture.",
            description:
              "Costa Rica is one of the world's great coffee-growing countries, and this session puts that heritage front and center. Between tastings and a walk-through of the process from bean to cup, it's a genuine cultural experience — and a welcome breather between the day's technical sessions.",
          },
        ],
      },
      {
        start: "2:00 PM",
        duration: 90,
        sessions: [
          {
            title: "GRSS/CS Workshop",
            blurb: "Discover where Computer Science meets Geoscience & Remote Sensing.",
            description:
              "Computer Science rarely gets paired with Geoscience and Remote Sensing at LATAM events — which is exactly why this joint session exists. GRSS and CS come together on a shared technical topic, opening your eyes to how much overlap, and opportunity, exists between IEEE societies you might never have considered working with.",
          },
          {
            title: "Hackathon Presentation",
            blurb: "Topic and details to be announced.",
            tag: "TBD",
          },
        ],
      },
      {
        start: "3:30 PM",
        duration: 30,
        sessions: [{ title: "Coffee Break", blurb: "Recharge and network informally.", tag: "Break" }],
      },
      {
        start: "4:00 PM",
        duration: 60,
        sessions: [
          {
            title: "Workshop 4 — Technical Activity",
            blurb: "A hands-on look at the impacts of AI in software engineering, led by Grace.",
            tag: "Grace",
            description:
              "Grace leads a deep dive into how AI is reshaping software engineering in practice, not theory. Expect a genuinely technical, industry-grade session aimed at the skills that are becoming non-negotiable for anyone building software today.",
          },
          {
            title: "Workshop 5 — Technical Activity",
            blurb: "A second industry-led technical deep dive, running in parallel with Workshop 4.",
            description:
              "Running alongside Workshop 4, this second industry-led session tackles a different technical topic chosen by the speaker — another chance to pick up frontier skills that go straight onto your resume.",
          },
          {
            title: "Mentoring — Session 2",
            blurb: "Follow-up conversation to build on the first mentoring session.",
            description:
              "The second mentoring conversation of the week, building directly on what came up in session one. This is where the relationship starts to get specific — real questions, real feedback, real follow-through.",
          },
        ],
      },
      {
        start: "5:00 PM",
        duration: 60,
        sessions: [
          {
            title: "IEEE-CS Training — Closing Remarks",
            blurb: "Lightning talks plus an open Q&A on IEEE-CS volunteering opportunities.",
            description:
              "IEEE-CS runs dozens of volunteering initiatives that almost nobody in LATAM knows exist. This closing session uses rapid-fire lightning talks to surface them, then opens the floor for an honest Q&A — bring every question you have about how to actually start volunteering.",
          },
        ],
      },
      {
        start: "6:00 PM",
        duration: 60,
        sessions: [
          {
            title: "Dinner & Nations Fair Preparation",
            blurb: "Delegations set up their country booths ahead of the Nations Fair.",
            description:
              "Before the formal dinner, each delegation gets time to set up their booth for that night's Nations Fair — organizing the food, crafts, and decorations that will represent their country in a few hours.",
          },
        ],
      },
      {
        start: "7:00 PM",
        duration: 60,
        sessions: [
          {
            title: "Dinner, Awards & Recognitions",
            blurb: "Formal dinner with Regional Challenge awards and folk dancing.",
            tag: "Regional Challenge Awards",
            description:
              "A formal sit-down dinner built around recognizing the teams and chapters who competed in the Regional Challenge. Expect an awards ceremony, some well-earned applause, and folk dancing to close things out on a high note.",
          },
        ],
      },
      {
        start: "8:00 PM",
        duration: 90,
        sessions: [
          {
            title: "Nations Fair",
            blurb: "Delegations showcase their country's food, crafts, and culture.",
            description:
              "Every delegation gets a booth to represent their country — food, crafts, music, culture, all in one room. It's one of the most beloved traditions at IEEE LATAM events, and a genuine, hands-on way to experience the diversity of the region you're part of.",
          },
        ],
      },
    ],
  },
  {
    id: "day3",
    shortLabel: "Day 3",
    dateLabel: "Sept 22",
    heading: "Closing & LATAMTech Handoff",
    blocks: [
      {
        start: "8:00 AM",
        duration: 30,
        sessions: [{ title: "LATAMTech Registration", tag: "LATAMTech" }],
      },
      {
        start: "8:30 AM",
        duration: 30,
        sessions: [{ title: "LATAMTech Opening Ceremony", tag: "LATAMTech" }],
      },
      {
        start: "9:00 AM",
        duration: 60,
        sessions: [
          {
            title: "IEEE CS 80th Anniversary + CS Lightning Talks",
            blurb: "Celebrate IEEE-CS's 80th anniversary and hear quick takes on current Computer Society topics.",
            description:
              "2026 marks 80 years of IEEE Computer Society — a milestone worth pausing for. This session opens with a commemorative look back at CS's history and impact, then shifts into lightning talks covering what the society is working on right now.",
          },
        ],
      },
      {
        start: "10:00 AM",
        duration: 30,
        sessions: [{ title: "Coffee Break", blurb: "Recharge and network informally.", tag: "Break" }],
      },
      {
        start: "10:30 AM",
        duration: 60,
        sessions: [
          {
            title: "Sponsors Space",
            blurb: "Meet sponsors and explore real job, internship, and product opportunities.",
            description:
              "This is where CLASYPCS gets practical: sponsors set up to talk directly with you about jobs, internships, and the products they're building. Come with your resume and your questions — the connections you make here can outlast the event itself.",
          },
          { title: "LATAMTech Keynote 1", tag: "LATAMTech" },
        ],
      },
      {
        start: "11:30 AM",
        duration: 30,
        sessions: [
          {
            title: "CLASYPCS Closing Remarks",
            blurb: "Wrap-up and calls to action — grants, volunteering — before LATAMTech continues.",
            description:
              "LATAMTech keeps going, but this is the moment CLASYPCS officially wraps. The organizing committee closes out the three days with final thoughts and a clear set of calls to action — apply for that grant, start volunteering, stay in touch with the people you met.",
          },
        ],
      },
    ],
  },
];

const MIN_PX = 34;
const MAX_PX = 300;
const PX_PER_MINUTE = 2;

function blockHeight(duration: number): number {
  return Math.min(Math.max(duration * PX_PER_MINUTE, MIN_PX), MAX_PX);
}

function formatDuration(duration: number): string {
  if (duration < 60) return `${duration} min`;
  const hours = duration / 60;
  return Number.isInteger(hours) ? `${hours} h` : `${hours.toFixed(1)} h`;
}

const agenda = agendaData.map((day) => ({
  ...day,
  blocks: day.blocks.map((block) => ({
    ...block,
    pxHeight: blockHeight(block.duration),
    durationLabel: formatDuration(block.duration),
  })),
}));

const activeDayId = ref(agenda[1].id);
const currentDay = computed(() => agenda.find((day) => day.id === activeDayId.value) ?? agenda[0]);

const activeSession = ref<AgendaSession | null>(null);

function openSession(session: AgendaSession) {
  if (!session.description) return;
  activeSession.value = session;
}

function closeSession() {
  activeSession.value = null;
}

const LATAMTECH_URL = "https://2026.ieee-latamtech.org/";
</script>

<template>
  <section id="agenda" class="container lg:w-[80%] py-10 sm:py-14">
    <div class="text-center mb-10">
      <h2 class="text-lg text-primary text-center mb-2 tracking-wider">Agenda</h2>
      <h2 class="text-3xl md:text-4xl text-center font-bold mb-4">
        Event
        <span class="text-transparent bg-gradient-to-r from-[#D247BF] to-primary bg-clip-text">
          Schedule
        </span>
      </h2>
      <p class="text-xl text-muted-foreground max-w-2xl mx-auto">
        Tentative schedule, subject to change. Block height reflects session length — tap any session for a quick summary.
      </p>
    </div>

    <!-- Day selector -->
    <div class="flex justify-center gap-2 mb-10 flex-wrap">
      <button
        v-for="day in agenda"
        :key="day.id"
        @click="activeDayId = day.id"
        class="px-5 py-2.5 rounded-full border text-sm font-semibold transition-all duration-200"
        :class="
          activeDayId === day.id
            ? 'bg-gradient-to-r from-[#D247BF] to-primary text-white border-transparent shadow-lg scale-105'
            : 'bg-muted/60 dark:bg-card border-border text-muted-foreground hover:text-foreground hover:border-primary/40'
        "
      >
        {{ day.shortLabel }} · {{ day.dateLabel }}
      </button>
    </div>

    <div class="text-center mb-8">
      <h3 class="text-xl font-bold">{{ currentDay.heading }}</h3>
    </div>

    <!-- All-day banner -->
    <div v-if="currentDay.allDay" class="mb-8 max-w-3xl mx-auto">
      <button
        v-for="session in currentDay.allDay"
        :key="session.title"
        type="button"
        @click="openSession(session)"
        class="w-full text-left p-4 rounded-xl border border-dashed border-primary/40 bg-primary/5 hover:bg-primary/10 transition-colors"
      >
        <div class="flex items-center justify-between gap-2">
          <p class="font-semibold">{{ session.title }}</p>
          <Badge variant="secondary">All day</Badge>
        </div>
        <p v-if="session.blurb" class="text-sm text-muted-foreground mt-1">{{ session.blurb }}</p>
        <p v-if="session.tag" class="text-xs text-muted-foreground mt-1 italic">{{ session.tag }}</p>
      </button>
    </div>

    <!-- Proportional timeline -->
    <div class="relative pl-6 sm:pl-10 border-l-2 border-primary/20 max-w-4xl mx-auto">
      <div
        v-for="block in currentDay.blocks"
        :key="block.start"
        class="relative pb-4"
        :style="{ minHeight: block.pxHeight + 'px' }"
      >
        <span
          class="absolute -left-[31px] sm:-left-[47px] top-1 w-4 h-4 rounded-full bg-gradient-to-r from-[#D247BF] to-primary border-2 border-background"
        />
        <div class="flex items-baseline gap-2 mb-2 text-primary font-semibold text-sm tracking-wide">
          <Clock class="w-4 h-4" />
          {{ block.start }}
          <span class="text-muted-foreground font-normal text-xs">· {{ block.durationLabel }}</span>
        </div>

        <div class="flex gap-3 items-stretch overflow-x-auto pb-1 -mx-1 px-1">
          <button
            v-for="session in block.sessions"
            :key="session.title"
            type="button"
            @click="openSession(session)"
            class="flex-1 min-w-[180px] text-left p-3 rounded-xl border transition-all duration-150"
            :class="
              session.description
                ? 'bg-muted/60 dark:bg-card hover:border-primary/50 hover:shadow-md hover:-translate-y-0.5 cursor-pointer'
                : 'bg-muted/30 dark:bg-card/60 cursor-default'
            "
          >
            <p class="font-semibold leading-snug text-sm">{{ session.title }}</p>
            <p v-if="session.blurb" class="text-xs text-muted-foreground mt-1 leading-relaxed">
              {{ session.blurb }}
            </p>
            <Badge v-if="session.tag" variant="secondary" class="mt-2 text-[10px] font-normal">
              {{ session.tag }}
            </Badge>
          </button>
        </div>
      </div>
    </div>

    <!-- LATAMTech handoff -->
    <div
      v-if="currentDay.id === 'day3'"
      class="mt-10 p-6 rounded-xl border border-primary/20 bg-gradient-to-r from-[#D247BF]/10 to-primary/10 text-center max-w-4xl mx-auto"
    >
      <div class="flex justify-center mb-2">
        <Sparkles class="w-6 h-6 text-primary" />
      </div>
      <h3 class="text-xl font-bold mb-2">CLASYPCS wraps up at 11:30 AM</h3>
      <p class="text-muted-foreground mb-4 max-w-xl mx-auto">
        From there, the celebration continues as part of
        <span class="font-semibold text-foreground">LATAMTech 2026</span> — keynotes, lunch, micro-mentoring, and dinner.
      </p>
      <Button as-child>
        <a :href="LATAMTECH_URL" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-2">
          Continue to LATAMTech 2026
          <ExternalLink class="w-4 h-4" />
        </a>
      </Button>
    </div>

    <!-- Quick-look popup -->
    <Teleport to="body">
      <div
        v-if="activeSession"
        class="fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/60 backdrop-blur-sm"
        @click.self="closeSession"
      >
        <div class="w-full max-w-sm rounded-xl border bg-card p-5 shadow-xl relative">
          <button
            type="button"
            @click="closeSession"
            class="absolute top-3 right-3 text-muted-foreground hover:text-foreground"
            aria-label="Close"
          >
            <X class="w-4 h-4" />
          </button>

          <p class="font-bold pr-6">{{ activeSession?.title }}</p>
          <p v-if="activeSession?.tag" class="text-sm text-muted-foreground mt-0.5">
            {{ activeSession.tag }}
          </p>

          <p v-if="activeSession?.description" class="text-sm text-muted-foreground leading-relaxed mt-4">
            {{ activeSession.description }}
          </p>
        </div>
      </div>
    </Teleport>
  </section>
</template>
