# Mooshie Moments - GitHub Ready Files

Upload these files to your GitHub repo, maintaining the folder structure.

## Files to Upload:

```
public/
  └── activities.json          (15 MB - production data)

src/
  ├── hooks/
  │   └── useActivities.js     (updated data loader)
  └── components/
      └── screens/
          ├── ActivityDetail.jsx   (new: Extended Play, Parent Coaching, Tags)
          └── DiscoverScreen.jsx   (new: Lifesavers section)
```

## What Changed:

1. **activities.json** - 5,516 activities with new fields:
   - `parental_coaching` - Expert guidance for parents
   - `mooshie_moment` - Magic moment to watch for
   - `extended_play` / `infinite_star` - Ways to extend activities
   - `tags` - Filterable activity tags

2. **ActivityDetail.jsx** - New UI sections:
   - Extended Play (Premium feature)
   - Parent Coaching (Expert tips)
   - Activity Tags display

3. **DiscoverScreen.jsx** - New Lifesavers section:
   - Age-appropriate pain point topics
   - Replaces old Collections section

4. **useActivities.js** - Updated to parse new fields
