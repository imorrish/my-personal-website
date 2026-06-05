<script>
  import svelteLogo from './assets/svelte.svg'
  import viteLogo from './assets/vite.svg'
  import heroImg from './assets/hero.png'
  import Counter from './lib/Counter.svelte'
</script>

<section id="center">
  <div class="hero">
    <img src={heroImg} class="base" width="170" height="179" alt="" />
    <h1 class="name-title">Ian Morrish</h1>
    <p class="subtitle">ICT Expert | SharePoint & Information Management Specialist</p>
  </div>
  <div>
    <h1 class="section-title">Professional Summary</h1>
    <p>
      With over 45 years of experience in ICT, covering a broad range of technologies and industries, 
      I have spent the last 24 years specializing in SharePoint and information management solutions.
    </p>
  </div>
  <div class="bio-content">
    <p>
      Beyond deep technical expertise, I excel at translating complex technical concepts into high-level 
      strategic insights, often leading training sessions and architecture workshops for global customers.
    </p>
    <p>
      During my tenure at Information Leadership, I have played a key role in maturing the SharePoint practice. 
      As the company scaled to over 70 staff, my focus evolved to encompass the authorization and security 
      aspects of information, alongside implementing hybrid solutions to drive Microsoft 365 adoption.
    </p>
    <p>
      I am also a published author, having co-authored several books and managed websites recognized 
      for providing valuable industry-standard information and technical advice.
    </p>
  </div>
</section>

<section id="experience">
  <div class="experience-container">
    <h2 class="section-title">Professional Journey</h2>
    <p>A chronological progression of my career in ICT.</p>
    <ul class="experience-list">
      <li class="experience-item">
        <span class="item-label">Recent</span>
        <span class="item-content">Information Leadership</span>
      </li>
      <li class="experience-item">
        <span class="item-label"></span>
        <span class="item-content">Microsoft</span>
      </li>
      <li class="experience-item">
        <span class="item-label"></span>
        <span class="item-content">Advantage Group</span>
      </li>
      <li class="experience-item">
        <span class="item-label"></span>
        <span class="item-content">Glacier Systems</span>
      </li>
      <li class="experience-item">
        <span class="item-label"></span>
        <span class="item-content">ABComputers</span>
      </li>
      <li class="experience-item">
        <span class="item-label"></span>
        <span class="item-content">Marine Air Systems</span>
      </li>
      <li class="experience-item">
        <span class="item-label"></span>
        <span class="item-content">Digital Equipment Corporation (DEC)</span>
      </li>
      <li class="experience-item">
        <span class="item-label"></span>
        <span class="item-content">Department of Scientific and Industrial Research (DSIR)</span>
      </li>
    </ul>
  </div>
</section>


<div class="ticks"></div>

<section id="next-steps">
  <div id="social">
    <h2 class="icon">Connect with me</h2>
    <p>Let's connect on professional platforms</p>
    <ul class="links-list">
      <li>
        <a href="https://web.archive.org/web/*/http://wshfaq.com" target="_blank" rel="noreferrer">
          <svg class="button-icon" role="presentation" aria-hidden="true">
            <use href="/icons.svg#documentation-icon"></use>
          </svg>
          WSHFAQ.com (Wayback)
        </a>
      </li>
      <li>
        <a href="https://www.linkedin.com/in/ian-morrish-7578b510" target="_blank" rel="noreferrer">
          <svg class="button-icon" role="presentation" aria-hidden="true">
            <use href="/icons.svg#documentation-icon"></use>
          </svg>
          LinkedIn
        </a>
      </li>
    </ul>
  </div>

  <div id="docs">
    <h2 class="icon">Resources & Publications</h2>
    <p>Explore my professional works and publications</p>
    <ul class="links-list">
      <li class="resource-item">
        <span class="item-label">Resource</span>
        <a href="https://web.archive.org/web/*/http://wssdemo.com" target="_blank" rel="noreferrer">
          WSS Demo Site (Wayback)
        </a>
      </li>
      <li class="publication-item">
        <span class="item-label">Book</span>
        <a href="https://www.amazon.com/Teach-Yourself-Windows-Scripting-Host-Days/dp/0672313745" target="_blank" rel="noreferrer">
          Sam's Teach Yourself Windows Scripting Host in 21 Days
        </a>
      </li>
          <li class="publication-item">
        <span class="item-label">Book</span>
        <a href="https://www.amazon.com/SharePoint-2010-Enterprise-Architects-Guidebook/dp/0470643198" target="_blank" rel="noreferrer">
          SharePoint 2010 Enterprise Architect's Guidebook
        </a>
      </li>
    </ul>
  </div>
</section>

<div class="ticks"></div>
<section id="spacer"></section>
