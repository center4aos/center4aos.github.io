---
layout: default
title: Apply to the CAOS Advisory Board
permalink: /advisory-board/apply/
description: Application form for the CAOS Advisory Board.
initial_focus: title
formspree_id: xbgyzbwo
ancestors:
- title: CAOS Advisory Board
  url: "/advisory-board/"
---

To apply to join the CAOS Advisory Board, complete the form below. To learn what CAOS asks of advisors and what advisors can expect from CAOS, see [CAOS Advisory Board Roles and Responsibilities]({{ "/advisory-board/roles/" | relative_url }}).

<div data-fs-success role="alert" tabindex="-1" id="apply-success">
<p>Thank you. CAOS has received your application and will be in touch within three working days.</p>
</div>

<div data-fs-error role="alert"></div>

<form id="apply-form" action="https://formspree.io/f/{{ page.formspree_id }}" method="POST" aria-label="Advisory Board application">

  <div>
    <label for="apply-name">Full name <span aria-hidden="true">*</span></label>
    <input type="text" id="apply-name" name="name" required autocomplete="name" data-fs-field>
    <span data-fs-error="name"></span>
  </div>

  <div>
    <label for="apply-email">Email address <span aria-hidden="true">*</span></label>
    <input type="email" id="apply-email" name="email" required autocomplete="email" data-fs-field>
    <span data-fs-error="email"></span>
  </div>

  <div>
    <label for="apply-expertise">Briefly tell us about your areas of knowledge, experience, or expertise <span aria-hidden="true">*</span></label>
    <textarea id="apply-expertise" name="expertise" rows="5" required data-fs-field></textarea>
    <span data-fs-error="expertise"></span>
  </div>

  <div>
    <label for="apply-communities">What disability and/or open-source communities or organizations are you involved with? Please tell us about your connection or involvement (include links if helpful). <span aria-hidden="true">*</span></label>
    <textarea id="apply-communities" name="communities" rows="5" required data-fs-field></textarea>
    <span data-fs-error="communities"></span>
  </div>

  <div>
    <label for="apply-location">Location: Please tell us where you are based, including country, state/province, and city (we do not need your address). <span aria-hidden="true">*</span></label>
    <input type="text" id="apply-location" name="location" required autocomplete="off" data-fs-field>
    <span data-fs-error="location"></span>
  </div>

  <div>
    <label for="apply-other">Is there anything else you'd like us to know about you and your work? (optional)</label>
    <textarea id="apply-other" name="other" rows="4" data-fs-field></textarea>
    <span data-fs-error="other"></span>
  </div>

  <input type="hidden" id="apply-subject" name="subject" value="Advisory Board application">
  <input type="hidden" name="tags" value="advisory-board,status: new">

  <div>
    <button type="submit" data-fs-submit-btn>Submit application</button>
  </div>

</form>

<script>
  window.formspree = window.formspree || function () { (formspree.q = formspree.q || []).push(arguments); };
  formspree('initForm', { formElement: '#apply-form', formId: '{{ page.formspree_id }}' });

  document.addEventListener('DOMContentLoaded', function () {
    var success = document.getElementById('apply-success');
    if (success) {
      new MutationObserver(function () {
        if (success.offsetParent !== null) success.focus();
      }).observe(success, { attributes: true, attributeFilter: ['style', 'class'] });
    }

    // Put the applicant's name in the issue title. Without this script the
    // title stays "Advisory Board application".
    var name = document.getElementById('apply-name');
    var subject = document.getElementById('apply-subject');
    function setSubject() {
      var value = name.value.trim();
      subject.value = value ? 'Advisory Board application: ' + value : 'Advisory Board application';
    }
    name.addEventListener('input', setSubject);
    name.addEventListener('change', setSubject);
  });
</script>
<script src="https://unpkg.com/@formspree/ajax@1" defer></script>

---

## Privacy and records

Your answers are sent to CAOS through our form provider, Formspree, and kept in a private CAOS tracking system that only CAOS Maintainers can see. We use them only to consider your application, to contact you about it, and, if you're appointed, to prepare your public listing, which you approve before it's published. Otherwise, we never share or sell your information.

CAOS keeps applications from accepted applicants for as long as they serve on the Advisory Board, plus two years after they leave. Declined or withdrawn applications are kept for two years after the decision. The [CAOS Advisory Board Charter]({{ "/governance/library/committees/advisory-board-charter.html" | relative_url }}) has the details.
