# 2024-11-18 13:00-14:00 CET

Link: https://liu-se.zoom.us/j/62128717764?pwd=QnYyRVFOeEtQZHJGSEpHUlJBcTlNZz09

All roadmap changes decided on and discussions can be found in https://docs.google.com/spreadsheets/d/1Q94qpVXeQhywaTuMDrNunIkWJJ_oA4oJ0XXmlEBG_Hc/edit?usp=sharing . Listing only some major points here:
* We will aim for more frequent releases of new versions going forward. To facilitate this we will make sure to have these dev meetings every month.
* Dev meetings will happen every 4th week, at the same time as today. This means that the next one will be on December 16, 13:00-14:00 CET (add to  your calendar as recurring, every 4th week :slightly_smiling_face:)
  * Meeting link will be https://liu-se.zoom.us/j/62128717764?pwd=QnYyRVFOeEtQZHJGSEpHUlJBcTlNZz09
  * I will also post reminders here on slack
* Review policies:
  * When planned change is added to roadmap people can write up their name as reviewer. Then that person should approve of change before merging.
  * We are not updating the roadmaps with the entries and reviewers from the meeting document above. If there is a roadmap entry where you want to be added as reviewer let us know by replying to this message on slack.
  * Apart from reviewers listed in roadmap we only require one approving review before merge.

# 2024-08-05

Next meeting will be 1400 CEST on https://liu-se.zoom.us/j/62128717764?pwd=QnYyRVFOeEtQZHJGSEpHUlJBcTlNZz09

* Brief discussion between atendees. No noteworthy changes decided.

# 2024-06-24

1. Progress towards next tagged version (v0.2.0): How close are we? When do we expect to have this complete? 
      -	https://github.com/mllam/neural-lam/pulls?q=milestone%3Av0.2.0
      - @leifdenby will complete [PR](https://github.com/mllam/neural-lam/pull/32) this week and ask for reviews
2. Discussion for following release (v0.3.0): Are all changes we want included, or are some missing? How are discussions progressing? 
      -	https://github.com/mllam/neural-lam/pulls?q=milestone%3Av0.3.0
      - likely that zarr-reading will be merged in first, generalising graph construction will be based on this
      - discussion around graph construction (e.g. work in https://github.com/mllam/neural-lam/issues/4) will continue on [weather-model-graphs](https://github.com/mllam/weather-model-graphs)
3. Longer term: Are you working on anything not currently on the roadmap? Is there something in neural-lam that you are missing? Are you working on something, but not sure how to fit it into neural-lam?
   - (*we didn't have time to discuss this item*)
4. Is there a need for some more defined roles around the Neural-LAM codebase (e.g. "maintainers", "core developers"). And if so, who should have these roles?
   - no strict roles for now, we want to motivate people to review things they have interest and understanding in. Please tag people you think have an interest. @leifdenby is happy to do reviews in general, and ... (feel free to add yourself here)
5. What do we require for merging PRs? An ok from one or multiple such "maintainers"?
   - we agreed that nothing will be merged without being on the roadmap
   - to get things on the roadmap we will use the develop calls to discuss and adapt the roadmap, please come to the developer calls to explain your idea so we can build the thing you need together 😄 
6. AOB
   - next meeting 1400 CEST 5 august 2024
