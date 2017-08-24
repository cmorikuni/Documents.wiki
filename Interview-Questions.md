***GENERAL QUESTIONS*** (personal to candidate to put them at ease)

1.  What are your career goals?

2.  Why are you applying for this job?

3.  Please describe your formal educational & training background.

4.  Can you describe your experience in (see predetermined list of categories by position type)?

5.  Do you do any personal projects outside of work or school?

6.  How do you keep your skills up to date?

7.  What happens when you go into your browser, go to Google, type in a search and hit enter?

***EQ***

1.  Who inspires you and why?
    
    Peek into who the interviewee models him/herself after.

2.  If you were starting a company tomorrow, what would be its top three values?
    
    Validates if the interviewee's values align with ours.

3.  If business priorities change, describe how you would help your team understand and carry out the shifted goals?
    
    Checks the interviewee's flexibility and willingness to carry out change.

4.  Did you build lasting friendships while working at another job?

    Shows how much the interviewee values work relationships and if they spend time with their coworkers.

5.  What skill or expertise do you feel like you're still missing?

    Expresses the interviewee's curiosity and desire to learn. For great candidates there should be a lot of things here.

6.  Can you teach me something, as if I've never heard of it before or if I was a 6 year old? (Modify for the position: SW - database, linked list, array)

    Shows if the interviewee can communicate with not technical clients and deal with frustration.

7.  What are the top three factors you would attribute to your success?

    Does the interviewee talk about the team or is it all about them?

***INTERPERSONAL SKILLS***

1.  If you were involved in a serious disagreement with your co-workers, what would you do to remedy the situation?

2.  A user is voicing his concerns regarding problems resulting from the system your project team recently installed. He is screaming at you and demanding immediate resolution. Please explain what you would do in working out a solution.

3.  Supervisor. As a supervisor, you will be in constant contact with your subordinates, as well as user and management personnel. Can you describe what you presently do to ensure a good working relationship with the people you deal with?

4.  Supervisor. A team member voices displeasure in the manner in which you are managing a project. Please explain how you would go about dealing with this situation.

***JOB KNOWLEDGE***

1.  There are occasions when it will be necessary for you to implement a project in a very short time frame. Please tell the panel what steps you would take to get the job done.

2.  In order to produce the best product possible, a thorough test of the system is necessary. Please describe the steps you would take to ensure the quality of the product.

3.  As a member of a large systems development project team, you have been given an assignment to develop a module that might read and update a large number of records. Descriptions of the requirements and a basic flow diagram have been provided to you. Please describe in detail the steps you would take to complete your assignment.

4.  The position you are applying for lists programming as one of your responsibilities. Can you describe what the attributes are of a well-written program?

5.  You have been assigned to develop a program. Once the program has been designed and coded, it must be tested prior to marking it complete. Please describe in detail the steps you would normally take in testing your program?

***RETAINED SERVICES COMPETENCY***

1.  Have you ever used IIS (Internet Information Services) or any other web server?

2.  How would you debug:

    1.  Remove “X-Powered-BY PHP” heading from a website

    2.  Dropped SMTP mail to a client

3.  Customer Relations

    1.  What is the appropriate response time to a customer inquiry?

    2.  How would you handle a distressed/upset client?

    3.  If a service or website goes down, what is your first reaction?

4.  Task Prioritization/Stress

    1.  Given 10 tasks from clients and other employees, how would you proceed?

    2.  With 12hrs of work in an 8hr day, how would you go about your day?

    3.  What do you do when you have multiple school deadlines for several classes?

***GENERAL DESIGN QUESTIONS***

1.  Describe your creative process.

2.  How much experience do you have designing for websites? Describe your process.

3.  Tell me about the goals of this project and the thought process behind your solution.

4.  (For students) Have you done any client work? Describe how you landed the job and give us an overview of how you executed the project.

5.  What questions do you ask before you begin any design project? What information is most important?

6.  Tell us about a time when you had to balance multiple competing priorities.

7.  Tell us about a project you completed that made you the most proud? Why was it successful?

8.  Have you done any work where you had to collaborate with other designers? If so, what were the challenges and strong points?

9.  Where do you seek inspiration?

10. How would you describe your design style?

11. What design software do you use?

12. Which elements of design do you consider the most important?

13. Are you working on any passion projects at the moment that you would like to share with us?

14. What do you think of our work?

15. Are you affiliated with any local, design-related organizations?

***GENERAL DEV COMPETENCY***

1.  Describe the project you've worked on that you're proudest of. What did you do that worked out particularly well?

2.  Describe the project you've worked on that you're least proud of. What would you do differently?

3.  If I have a Web application that I find is still running (via top/ps/whatever) but users are getting ‘connection refused’ when trying to access it, how would I go about diagnosing the problem?

4.  Do they know the difference between blackbox and whitebox testing?

5.  Are they familiar with unit testing vs integration testing?

6.  What tools do they use to debug and how?

7.  Do they know how to get around different systems using the command line?

8.  Which languages are you most comfortable with? (PHP, JS, LESS, Python, any OOP language)

9.  What source control systems have you worked with?

10. What blogs or podcasts do you read/listen to?

11. If you had to write a blog about something that you didn't know or understand how would you go about doing that? For example, NP-Complete, machine learning, dynamic programming.

***NEW GRAD COMPETENCY***

1.  Refactor this statement:

```
if (!a || !b || !c || !d || !e) {}
```

```
if !(a && b && c && d && e) {}
```

2.  http://www.dispersiondesign.com/articles/time/determining\_leap\_years
    A year is a leap year if it's divisible by 4, unless it's also divisible by 100. It's not a leap year if it's divisible by 100 unless it's also divisible by 400.

```
var isLeapYear;

if (year % 4 === 0) {
      // Divisible by 4
      if (year % 100 === 0) {
            // Divisible by 100
            if (year % 400 === 0) {
                  // Divisible by 400
                  isLeapYear = 1;
            } else {
                  // Not divisible by 400
                  isLeapYear = 0;
            }
      } else {
            // Not divisible by 100
            isLeapYear = 1;
      }
} else {
      // Not divisible by 4
      isLeapYear = 0;
}
```

```
var isLeapYear;

if ((year % 4) || ((year % 100 === 0) && (year % 400))) {
      isLeapYear = 0;
} else {
      isLeapYear = 1;
}
```

```
var isLeapYear = (year % 4) || ((year % 100 === 0) &&
      (year % 400)) ? 0 : 1;
```


3.  Do they understand the concept of a layered architecture? Using the example of MVC can they identify which layer should be responsible for a particular operation.

4.  Do they understand the concept of SOA? Describe some pros and cons for SOA?

5.  Do they understand how to create a well-defined interface for an object?

6.  Do they know how to extend an existing interface while maintaining backward compatibility?

7.  Do they understand when and how to user inheritance?

8.  Do they understand when and how to use threads?

***COMPETENCY***

1.  Describe a project they worked on? What would they have done differently?

2.  Do you know of CI-CD? Explain the process and tools used

3.  What source control systems have you worked with?

4.  Perform code review. Do they ask questions? (what is the code supposed to do, what standards do we look for, are there associated unit/acceptance tests). What are they identifying? What are they suggesting to the requestor?

For Interviewee:
```
// ORIGINAL CODE
void IRefundAdministrationService.ProcessRefundGiven(int refundStatudId, short year)
{
    var refundStatus = _context.REFUND_STATUS.Where(w => w.REFUND_STATUS_ID == refundStatudId).FirstOrDefault();
    var refundApplications = _context.REFUND_APPLICATION.Where(w => w.RF_YEAR == year && w.AVE_REFUND_AMOUNT > 0 && w.ADVANCE_RECEIVED > 0);
    REFUND_GIVEN refundGiven = null;

    decimal nAVE = 0;
    decimal tAvail = 0;
    decimal mARA = 0;
    short pNUM = 0;
    decimal tGiven = 0;
    decimal curResidual = 0;
    decimal curNextResidual = 0;
    decimal maxRef = 0;
    decimal priorRef = 0;

    decimal pRef = 0;
    decimal pARA = 0;
    decimal nARA = 0;

    bool repeatFlag = false;
    bool recalcFlag = false;
    bool recalcFlag2 = false;

    // For each unit that applied for refunds
    foreach (REFUND_APPLICATION refundApp in refundApplications)
    {
        tGiven = 0;
        nAVE = refundApp.AVE_REFUND_AMOUNT ?? 0;
        /*tAvail = refundApp.ENDING_ADVANCE ?? 0 - refundApp.UNIT_COST + refundApp.BEG_REF_AVAIL ?? 0;
        tAvail = tAvail - refundApp.REFUND_TO_DATE ?? 0;*/
    
        mARA = tAvail = (refundApp.ENDING_ADVANCE ?? 0 - refundApp.UNIT_COST + refundApp.BEG_REF_AVAIL ?? 0) - refundApp.REFUND_TO_DATE ?? 0;

        // mARA = tAvail;
        pNUM = refundApp.PARTICIPANTS ?? 0;

        var activityParticipants = _context.ACTIVITY_PARTICIPANT.Where(w =>     w.UNIT_ID == refundApp.UNIT_ID &&
            w.PYMT_RECD_DTE <= refundStatus.INTERVAL_STOP &&
            w.SHARE_COST > 0 && w.DWN_PYMT > 0 && w.IS_RECORD_DELETED == false);

    RepeatTag:

        curResidual = 0;
        curNextResidual = 0;

        // For each active participant
        foreach (ACTIVITY_PARTICIPANT activityPart in activityParticipants)
        {
            // on init false
            if (repeatFlag) { goto RepeatTag2; }

            // Most recent refund given
            refundGiven = _context.REFUND_GIVEN.Where(w => w.ACTIVITY_PARTICIPANT_ID == activityPart.ACTIVITY_PARTICIPANT_ID).OrderByDescending(o => o.RF_YEAR).FirstOrDefault();

            maxRef = activityPart.SHARE_COST;

            // Check for a prior refund
            if (refundGiven == null)
            {
                priorRef = 0;
            }
            else
            {
                priorRef = activityPart.REFUND_TO_DTE ?? 0;
                curResidual = refundGiven.NEXT_YEAR_RESIDUAL ?? 0;
            }

        RepeatTag2:
            if (priorRef > maxRef)
            {
                pNUM -= 1;
                pRef = 0;

                if (pNUM > 1)
                {
                    // pARA = participant avg refund amt
                    // pARA = total avail / participant number
                    pARA = mARA / pNUM;
                    // nARA = 3.66666 - 3.66 = .00666
                    nARA = pARA - (Convert.ToDecimal((Int32)(pARA * 100)) / 100);
                    // nAVE = 3.66666 - .00666 = 3.66
                    nAVE = pARA - nARA;
                }
                // pRef = 0;
                recalcFlag2 = true;
            }

            if (priorRef <= maxRef)
            {
                // Participants last refund calculations
                if (priorRef + nAVE + curResidual >= maxRef)
                {
                    recalcFlag = true;
                    recalcFlag2 = true;
                    pRef = maxRef - priorRef + curResidual;
                    pNUM -= 1;

                    if (pRef >= 10 || pRef + curResidual + priorRef >= maxRef)
                    {
                        mARA = mARA - pRef + curResidual;
                    }
                    else
                    {
                        curNextResidual = pRef + curResidual;
                    }

                    if (pNUM > 1)
                    {
                        // pARA = participant avg refund amt
                        // pARA = total avail / participant number
                        pARA = mARA / pNUM;
                        // nARA = 3.66666 - 3.66 = .00666
                        nARA = pARA - (Convert.ToDecimal((Int32)(pARA * 100)) / 100);
                        // nAVE = 3.66666 - .00666 = 3.66
                        nAVE = pARA - nARA;
                    }
                }
                else  // participant not maxed out
                {
                    pRef = nAVE + curResidual;
                }

                if (pRef + curResidual >= 10 || pRef + curResidual >= maxRef)
                {
                    // Add curr participants refund to tGiven
                    tGiven += pRef;
                }

                if (!repeatFlag)
                {
                    var newRefundGiven = new REFUND_GIVEN();
                    newRefundGiven.RF_YEAR = year;
                    newRefundGiven.ACTIVITY_PARTICIPANT_ID = activityPart.ACTIVITY_PARTICIPANT_ID;
                    newRefundGiven.REFUND_PRIOR_YEARS = priorRef;
                    newRefundGiven.REFUND_THIS_YEAR = pRef;
                    newRefundGiven.SHARE_COST = maxRef;
                    newRefundGiven.CURR_RESIDUAL = curNextResidual;
                    newRefundGiven.NEXT_YEAR_RESIDUAL = curNextResidual;

                    // recalcFlag == TRUE only when it's the participants last refund
                    if (!recalcFlag)
                    {
                        newRefundGiven.RECALC_FLAG = 1;
                    }
                    else
                    {
                        if (pRef + curResidual < 10 && pRef + curResidual + priorRef < maxRef || priorRef == maxRef)
                        {
                            newRefundGiven.RECALC_FLAG = 0;
                        }
                        else
                        {
                            newRefundGiven.RECALC_FLAG = 2;
                        }
                    }

                    newRefundGiven.M_ARA = mARA;
                    newRefundGiven.P_NUM = pNUM;

                    if (pNUM > 1)
                    {
                        // pARA = participant avg refund amt
                        // pARA = total avail / participant number
                        pARA = mARA / pNUM;
                        // nARA = 3.66666 - 3.66 = .00666
                        nARA = pARA - (Convert.ToDecimal((Int32)(pARA * 100)) / 100);
                        // nAVE = 3.66666 - .00666 = 3.66
                        nAVE = pARA - nARA;
                    }

                    newRefundGiven.N_AVE = nAVE;
                    newRefundGiven.ObjectState = Repository.Pattern.Infrastructure.ObjectState.Added;
                    _context.REFUND_GIVEN.Add(newRefundGiven);
                }
                else
                {
                    refundGiven.SHARE_COST = 0;
                    refundGiven.REFUND_THIS_YEAR = nAVE;

                    if (!recalcFlag2)
                    {
                        refundGiven.RECALC_FLAG = 1;
                    }
                    else
                    {
                        if (pRef + curResidual < 10)
                        {
                            refundGiven.RECALC_FLAG = 0;
                        }
                        else
                        {
                            //p_REF + curResidual + PriorRef >= MaxRef < 10
                            if (pRef + curResidual + priorRef >= maxRef && maxRef < 10)
                            {
                                refundGiven.RECALC_FLAG = 2;
                            }
                        }
                    }

                    refundGiven.M_ARA = mARA;
                    refundGiven.P_NUM = pNUM;
                    refundGiven.N_AVE = nAVE;

                    refundGiven.ObjectState = Repository.Pattern.Infrastructure.ObjectState.Modified;
                    _context.Entry(refundGiven).State = System.Data.Entity.EntityState.Modified;
                    recalcFlag2 = false;
                }
            }
        } // END: participant loop

        // Post participant loop: Application loop
        repeatFlag = false;

        if (recalcFlag)
        {
            refundApp.ADVANCE_RECEIVED_RECALC = mARA;
            refundApp.PARTICIPANTS_RECALC = pNUM;
            if (pNUM > 1)
            {
                // pARA = participant avg refund amt
                // pARA = total avail / participant number
                pARA = mARA / pNUM;
                // nARA = 3.66666 - 3.66 = .00666
                nARA = pARA - (Convert.ToDecimal((Int32)(pARA * 100)) / 100);
                // nAVE = 3.66666 - .00666 = 3.66
                nAVE = pARA - nARA;
            }

            refundApp.AVE_REFUND_AMOUNT_RECALC = nAVE;

            refundApp.ObjectState = Repository.Pattern.Infrastructure.ObjectState.Modified;
            _context.Entry(refundApp).State = System.Data.Entity.EntityState.Modified;
        }

        refundGiven = _context.REFUND_GIVEN.Include("ACTIVITY_PARTICIPANT").Where(w => w.RF_YEAR == year && w.ACTIVITY_PARTICIPANT.UNIT_ID == refundApp.UNIT_ID && w.RECALC_FLAG == 1).FirstOrDefault();

        if (refundGiven != null)
        {
            maxRef = refundGiven.SHARE_COST ?? 0;
            priorRef = refundGiven.REFUND_PRIOR_YEARS ?? 0;
            nAVE = refundApp.AVE_REFUND_AMOUNT_RECALC ?? 0;
            tGiven = 0;
            goto RepeatTag;
        }

        var refundGivens = _context.REFUND_GIVEN.Include("ACTIVITY_PARTICIPANT").Where(w => w.ACTIVITY_PARTICIPANT.UNIT_ID == refundApp.UNIT_ID && w.RECALC_FLAG == 2);

        foreach (REFUND_GIVEN refundGiv in refundGivens)
        {
            tGiven += refundGiv.REFUND_THIS_YEAR;
        }

        if (tGiven > 0)
        {
            //Debugging:
            //if (refundApp.UNIT_ID == 377) { System.Diagnostics.Debugger.Break(); }

            refundApp.END_REF_AVAIL = tAvail - tGiven;
            refundApp.ObjectState = Repository.Pattern.Infrastructure.ObjectState.Modified;
            _context.Entry(refundApp).State = System.Data.Entity.EntityState.Modified;
        }
        repeatFlag = false;
    } // END: refund application loop
}
```

For Us:
```
// ORIGINAL CODE
void IRefundAdministrationService.ProcessRefundGiven(int refundStatudId, short year)
{
    var refundStatus = _context.REFUND_STATUS.Where(w => w.REFUND_STATUS_ID == refundStatudId).FirstOrDefault();
    var refundApplications = _context.REFUND_APPLICATION.Where(w => w.RF_YEAR == year && w.AVE_REFUND_AMOUNT > 0 && w.ADVANCE_RECEIVED > 0);
    // CM: Entity Row Object
    REFUND_GIVEN refundGiven = null;

    // CM: Inits
    decimal nAVE = 0;
    decimal tAvail = 0;
    decimal mARA = 0;
    short pNUM = 0;
    decimal tGiven = 0;
    decimal curResidual = 0;
    decimal curNextResidual = 0;
    decimal maxRef = 0;
    decimal priorRef = 0;

    decimal pRef = 0;
    decimal pARA = 0;
    decimal nARA = 0;


    // CM: this flag is never set to TRUE
    bool repeatFlag = false;

    // CM: figure out these???
    bool recalcFlag = false;  // CM: set to true on participants last refund (~line 289)
    bool recalcFlag2 = false;

    // For each unit that applied for refunds
    foreach (REFUND_APPLICATION refundApp in refundApplications)
    {
        tGiven = 0;
        nAVE = refundApp.AVE_REFUND_AMOUNT ?? 0;
        /*tAvail = refundApp.ENDING_ADVANCE ?? 0 - refundApp.UNIT_COST + refundApp.BEG_REF_AVAIL ?? 0;
        tAvail = tAvail - refundApp.REFUND_TO_DATE ?? 0;*/
        // CM: tAvail is available pool
        mARA = tAvail = (refundApp.ENDING_ADVANCE ?? 0 - refundApp.UNIT_COST + refundApp.BEG_REF_AVAIL ?? 0) - refundApp.REFUND_TO_DATE ?? 0;

        // mARA = tAvail;
        pNUM = refundApp.PARTICIPANTS ?? 0;

        var activityParticipants = _context.ACTIVITY_PARTICIPANT.Where(w =>     w.UNIT_ID == refundApp.UNIT_ID &&
            w.PYMT_RECD_DTE <= refundStatus.INTERVAL_STOP &&
            w.SHARE_COST > 0 && w.DWN_PYMT > 0 && w.IS_RECORD_DELETED == false);

    RepeatTag:

        curResidual = 0;
        curNextResidual = 0;

        // For each active participant
        foreach (ACTIVITY_PARTICIPANT activityPart in activityParticipants)
        {
            // on init false
            if (repeatFlag) { goto RepeatTag2; }

            // Most recent refund given
            refundGiven = _context.REFUND_GIVEN.Where(w => w.ACTIVITY_PARTICIPANT_ID == activityPart.ACTIVITY_PARTICIPANT_ID).OrderByDescending(o => o.RF_YEAR).FirstOrDefault();

            maxRef = activityPart.SHARE_COST;

            // Check for a prior refund
            if (refundGiven == null)
            {
                priorRef = 0;
            }
            else
            {
                priorRef = activityPart.REFUND_TO_DTE ?? 0;
                curResidual = refundGiven.NEXT_YEAR_RESIDUAL ?? 0;
            }

        RepeatTag2:
            if (priorRef > maxRef)  // CM: participant already exceeded max refund.  Correct?
            {
                // CM: decrement participant number and set the refund to 0
                pNUM -= 1;
                pRef = 0;

                // CM: if there's more than one participant recal nAVE
                if (pNUM > 1)
                {
                    // pARA = participant avg refund amt
                    // pARA = total avail / participant number
                    pARA = mARA / pNUM;
                    // nARA = 3.66666 - 3.66 = .00666
                    nARA = pARA - (Convert.ToDecimal((Int32)(pARA * 100)) / 100);
                    // nAVE = 3.66666 - .00666 = 3.66
                    nAVE = pARA - nARA;
                }
                // pRef = 0;
                recalcFlag2 = true;
            }

            // CM: should be else
            //if (priorRef <= maxRef)
            else
            {
                // Participants last refund calculations
                if (priorRef + nAVE + curResidual >= maxRef)
                {
                    recalcFlag = true;
                    recalcFlag2 = true;
                    // CM: below is miscalculated due to adding back residual after accounting for it in if statement
                    // pRef = maxRef - priorRef + curResidual;
                    pRef = maxRef - priorRef;
                    pNUM -= 1;

                    // CM: below is miscalculated due to residual and the fact that pRef + priorRef is calulated above, this would be always == to maxRef.
                    // if (pRef >= 10 || pRef + curResidual + priorRef >= maxRef)
                    if (pRef >= 10)
                    {
                        //AH: Residual should not be added, pRef should already be the maximum amount that can be refunded this year
                        //mARA = mARA - pRef + curResidual;
                        mARA = mARA - pRef;
                    }
                    // CM: this is the participants last refund so they should never have residual, currNextResidual should be set elsewhere
                    /*else
                    {
                        curNextResidual = pRef + curResidual;
                    }*/

                    if (pNUM > 1)
                    {
                        // pARA = participant avg refund amt
                        // pARA = total avail / participant number
                        pARA = mARA / pNUM;
                        // nARA = 3.66666 - 3.66 = .00666
                        nARA = pARA - (Convert.ToDecimal((Int32)(pARA * 100)) / 100);
                        // nAVE = 3.66666 - .00666 = 3.66
                        nAVE = pARA - nARA;
                    }
                }
                else  // participant not maxed out
                {
                    pRef = nAVE + curResidual;
                    // CM: check for < 10 and calc nextResidual
                }

                //  CM: don't need residuals and checks since they're handled above.  pRef at this point is the fully granted amt to participant
                if (pRef + curResidual >= 10 || pRef + curResidual >= maxRef)
                {
                    // Add curr participants refund to tGiven
                    tGiven += pRef;
                }

                // CM: always TRUE.  check initialization comments
                if (!repeatFlag)
                {
                    // CM: write out refund record
                    var newRefundGiven = new REFUND_GIVEN();
                    newRefundGiven.RF_YEAR = year;
                    newRefundGiven.ACTIVITY_PARTICIPANT_ID = activityPart.ACTIVITY_PARTICIPANT_ID;
                    newRefundGiven.REFUND_PRIOR_YEARS = priorRef;
                    newRefundGiven.REFUND_THIS_YEAR = pRef;
                    newRefundGiven.SHARE_COST = maxRef;
                    newRefundGiven.CURR_RESIDUAL = curNextResidual;
                    newRefundGiven.NEXT_YEAR_RESIDUAL = curNextResidual;

                    // recalcFlag == TRUE only when it's the participants last refund
                    if (!recalcFlag)  // CM: !recalcFlag == TRUE in all cases except on last refund
                    {
                        // CM: figure out what RECALC_FLAG enums mean (0,1,2)???  Used in refund given queries
                        newRefundGiven.RECALC_FLAG = 1;
                    }
                    else  // CM: called on last refund to cap out
                    {
                        // CM: remove residuals???
                        // CM: checking for $10 limit and max refund limit
                        if (pRef + curResidual < 10 && pRef + curResidual + priorRef < maxRef || priorRef == maxRef)
                        {
                            newRefundGiven.RECALC_FLAG = 0;
                        }
                        else // CM: >= 10 || tot_ref >= maxRef && prior_ref == maxRef
                        {
                            newRefundGiven.RECALC_FLAG = 2;
                        }
                    }

                    // CM: update the pot and number of participants
                    newRefundGiven.M_ARA = mARA;
                    newRefundGiven.P_NUM = pNUM;

                    if (pNUM > 1)
                    {
                        // pARA = participant avg refund amt
                        // pARA = total avail / participant number
                        pARA = mARA / pNUM;
                        // nARA = 3.66666 - 3.66 = .00666
                        nARA = pARA - (Convert.ToDecimal((Int32)(pARA * 100)) / 100);
                        // nAVE = 3.66666 - .00666 = 3.66
                        nAVE = pARA - nARA;
                    }

                    // CM: update participants refund and store object
                    newRefundGiven.N_AVE = nAVE;
                    newRefundGiven.ObjectState = Repository.Pattern.Infrastructure.ObjectState.Added;
                    _context.REFUND_GIVEN.Add(newRefundGiven);
                }
                else // CM: never gets here.  !repeatFlag is always TRUE
                {
                    refundGiven.SHARE_COST = 0;
                    refundGiven.REFUND_THIS_YEAR = nAVE;

                    if (!recalcFlag2)
                    {
                        refundGiven.RECALC_FLAG = 1;
                    }
                    else
                    {
                        if (pRef + curResidual < 10)
                        {
                            refundGiven.RECALC_FLAG = 0;
                        }
                        else
                        {
                            //p_REF + curResidual + PriorRef >= MaxRef < 10
                            if (pRef + curResidual + priorRef >= maxRef && maxRef < 10)
                            {
                                refundGiven.RECALC_FLAG = 2;
                            }
                        }
                    }

                    refundGiven.M_ARA = mARA;
                    refundGiven.P_NUM = pNUM;
                    refundGiven.N_AVE = nAVE;

                    refundGiven.ObjectState = Repository.Pattern.Infrastructure.ObjectState.Modified;
                    _context.Entry(refundGiven).State = System.Data.Entity.EntityState.Modified;
                    recalcFlag2 = false;
                }
            }
        } // END: participant loop

        // Post participant loop: Application loop
        repeatFlag = false;

        if (recalcFlag)
        {
            refundApp.ADVANCE_RECEIVED_RECALC = mARA;
            refundApp.PARTICIPANTS_RECALC = pNUM;
            if (pNUM > 1)
            {
                // pARA = participant avg refund amt
                // pARA = total avail / participant number
                pARA = mARA / pNUM;
                // nARA = 3.66666 - 3.66 = .00666
                nARA = pARA - (Convert.ToDecimal((Int32)(pARA * 100)) / 100);
                // nAVE = 3.66666 - .00666 = 3.66
                nAVE = pARA - nARA;
            }

            refundApp.AVE_REFUND_AMOUNT_RECALC = nAVE;

            refundApp.ObjectState = Repository.Pattern.Infrastructure.ObjectState.Modified;
            _context.Entry(refundApp).State = System.Data.Entity.EntityState.Modified;
        }

        refundGiven = _context.REFUND_GIVEN.Include("ACTIVITY_PARTICIPANT").Where(w => w.RF_YEAR == year && w.ACTIVITY_PARTICIPANT.UNIT_ID == refundApp.UNIT_ID && w.RECALC_FLAG == 1).FirstOrDefault();

        if (refundGiven != null)
        {
            maxRef = refundGiven.SHARE_COST ?? 0;
            priorRef = refundGiven.REFUND_PRIOR_YEARS ?? 0;
            nAVE = refundApp.AVE_REFUND_AMOUNT_RECALC ?? 0;
            tGiven = 0;
            goto RepeatTag;
        }

        var refundGivens = _context.REFUND_GIVEN.Include("ACTIVITY_PARTICIPANT").Where(w => w.ACTIVITY_PARTICIPANT.UNIT_ID == refundApp.UNIT_ID && w.RECALC_FLAG == 2);

        foreach (REFUND_GIVEN refundGiv in refundGivens)
        {
            tGiven += refundGiv.REFUND_THIS_YEAR;
        }

        if (tGiven > 0)
        {
            //Debugging:
            //if (refundApp.UNIT_ID == 377) { System.Diagnostics.Debugger.Break(); }

            refundApp.END_REF_AVAIL = tAvail - tGiven;
            refundApp.ObjectState = Repository.Pattern.Infrastructure.ObjectState.Modified;
            _context.Entry(refundApp).State = System.Data.Entity.EntityState.Modified;
        }
        repeatFlag = false;
    } // END: refund application loop
}
```
