# Source for Home

```html
<style>
.hero { text-align: center; margin-bottom: 50px }
.hero h1 { font-size: 3rem; font-weight: bold }
.hero p { font-size: 1.5rem; line-height: 1.3 }
</style>
<div class="hero">
  <h1>Fanray</h1>
  <p>A simple and elegant blog built on .NET Core. <br> Free and Open Source.</p>
</div>

<!--Carousel Wrapper-->
<style>
.carousel-control-prev-icon, .carousel-control-next-icon {
      background-color: skyblue;
	  padding-bottom:60px;
  }
.carousel-caption {
    position: relative;
    left: 0;
    top: 0;
	padding-bottom: 40px;
	color: #000
}
.carousel-indicators li {
    width: .625rem;
    height: .625rem;
    cursor: pointer;
	background-color: #000
}
</style>
<div id="home-slides" class="carousel slide carousel-fade" data-ride="carousel">
  <!--Indicators-->
  <ol class="carousel-indicators">
    <li data-target="#home-slides" data-slide-to="0" class="active"></li>
    <li data-target="#home-slides" data-slide-to="1"></li>
    <li data-target="#home-slides" data-slide-to="2"></li>
    <li data-target="#home-slides" data-slide-to="3"></li>
    <li data-target="#home-slides" data-slide-to="4"></li>
    <li data-target="#home-slides" data-slide-to="5"></li>
    <li data-target="#home-slides" data-slide-to="6"></li>
  </ol>
  <!--/.Indicators-->
  <!--Slides-->
  <div class="carousel-inner" role="listbox">
    <div class="carousel-item active">
      <img class="d-block w-100" src="https://raw.githubusercontent.com/wiki/FanrayMedia/fanraymedia.github.io/img/home/post-composer.png" alt="Post Composer">
      <div class="carousel-caption">
        <h3 class="h3-responsive">Post Composer</h3>
      </div>
    </div>
    <div class="carousel-item">
      <img class="d-block w-100" src="https://raw.githubusercontent.com/wiki/FanrayMedia/fanraymedia.github.io/img/home/clarity-theme.png" alt="Clarity Theme">
      <div class="carousel-caption">
        <h3 class="h3-responsive">Clarity Theme</h3>
      </div>
    </div>
    <div class="carousel-item">
      <img class="d-block w-100" src="https://raw.githubusercontent.com/wiki/FanrayMedia/fanraymedia.github.io/img/home/posts.png" alt="Blog Posts">
      <div class="carousel-caption">
        <h3 class="h3-responsive">Blog Posts</h3>
      </div>
    </div>
    <div class="carousel-item">
      <img class="d-block w-100" src="https://raw.githubusercontent.com/wiki/FanrayMedia/fanraymedia.github.io/img/home/page-composer.png" alt="Page Composer">
      <div class="carousel-caption">
        <h3 class="h3-responsive">Page Composer</h3>
      </div>
    </div>
    <div class="carousel-item">
      <img class="d-block w-100" src="https://raw.githubusercontent.com/wiki/FanrayMedia/fanraymedia.github.io/img/home/media-gallery.png" alt="Media Gallery">
      <div class="carousel-caption">
        <h3 class="h3-responsive">Media Gallery</h3>
      </div>
    </div>
    <div class="carousel-item">
      <img class="d-block w-100" src="https://raw.githubusercontent.com/wiki/FanrayMedia/fanraymedia.github.io/img/home/navigation.png" alt="Site Navigation">
      <div class="carousel-caption">
        <h3 class="h3-responsive">Site Navigation</h3>
      </div>
    </div>
    <div class="carousel-item">
      <img class="d-block w-100" src="https://raw.githubusercontent.com/wiki/FanrayMedia/fanraymedia.github.io/img/home/widgets.png" alt="Widgets">
      <div class="carousel-caption">
        <h3 class="h3-responsive">Widgets</h3>
      </div>
    </div>
  </div>
  <!--/.Slides-->
  <!--Controls-->
  <a class="carousel-control-prev" href="#home-slides" role="button" data-slide="prev">
    <span class="carousel-control-prev-icon" aria-hidden="true"></span>
    <span class="sr-only">Previous</span>
  </a>
  <a class="carousel-control-next" href="#home-slides" role="button" data-slide="next">
    <span class="carousel-control-next-icon" aria-hidden="true"></span>
    <span class="sr-only">Next</span>
  </a>
  <!--/.Controls-->
</div>
<!--/.Carousel Wrapper-->

<style>
.action { margin: 3rem 0 1rem 0; text-align: center }
</style>
<p class="action">
  <a href="/docs" class="btn btn-primary btn-lg active" role="button" aria-pressed="true">Get Started →</a>
</p>
```
