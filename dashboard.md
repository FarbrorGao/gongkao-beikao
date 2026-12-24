---
dashboard: true
layout: side
banner:
  quote: "The mind is everything. What you think you become."
  author: "Buddha"
  image: "https://images.unsplash.com/photo-1788651946293-893d6b217f34?q=80&w=1374&auto=format&fit=crop&ixlib=rb-4.1.0"
  quoteFont: "Didot,\"Bodoni MT\",Georgia,serif"
  images:
    - "https://images.unsplash.com/photo-1788651946293-893d6b217f34?q=80&w=1374&auto=format&fit=crop&ixlib=rb-4.1.0"
  mode: stats
  statsConfig:
    showDetails: true
    showLeft: true
    showCenter: true
    showRight: true
    leftStat: totalNotes
    centerStat: streak
    rightStats:
      - taskCompletion
      - connectivity
      - avgLinksPerNote
immersiveBackground: "https://images.unsplash.com/photo-1788651946293-893d6b217f34?q=80&w=1374&auto=format&fit=crop&ixlib=rb-4.1.0"
columns:
  - name: 日历
    color: "#6366f1"
    type: calendar
  - name: 微信读书
    color: "#6366f1"
    type: weread
    weread:
      widgets:
        - id: "w1"
          view: shelf
          progressFilters:
            - reading
          recencyFilters:
            - recent7
  - name: 数据视图
    color: "#6366f1"
    type: dataview
---

## 日历

## 微信读书

## 数据视图
