+++
title = "Contact"
description = "Have a project in mind? Fill in the form and we'll be in touch."
template = "page.html"
+++

Have a project in mind or want to explore a collaboration? Fill in the form below. We typically reply within two business days.

<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST" class="contact-form" novalidate>
  <input type="hidden" name="_language" value="en">

  <div class="form-row">
    <div class="form-field">
      <label for="name">Name <span aria-hidden="true">*</span></label>
      <input id="name" type="text" name="name" autocomplete="name" required placeholder="Jane Smith">
    </div>
    <div class="form-field">
      <label for="email">Email <span aria-hidden="true">*</span></label>
      <input id="email" type="email" name="email" autocomplete="email" required placeholder="hello@example.com">
    </div>
  </div>

  <div class="form-field">
    <label for="subject">Subject</label>
    <input id="subject" type="text" name="subject" placeholder="Project enquiry">
  </div>

  <div class="form-field">
    <label for="message">Message <span aria-hidden="true">*</span></label>
    <textarea id="message" name="message" rows="6" required placeholder="Tell us briefly about your project or needs…"></textarea>
  </div>

  <input type="text" name="_gotcha" style="display:none" tabindex="-1" aria-hidden="true">

  <button type="submit" class="btn btn-primary">Send Message</button>
</form>
