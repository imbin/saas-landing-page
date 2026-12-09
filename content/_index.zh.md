---
title: "首页"
date: 2023-10-24
type: landing

sections:
  - block: hero
    content:
      eyebrow: "面向产品团队的 Beacon"
      title: "从客户[反馈]中找到产品路线图的方向"
      text: "汇集 Slack、邮件、客服和应用内的反馈，用 AI 找出值得优先处理的需求。"
      primary_action:
        text: "免费开始"
        url: "#pricing"
        icon: rocket-launch
        style: gradient
      secondary_action:
        text: "了解运作方式"
        url: "#how-it-works"
        icon: play-circle
        style: ghost
      announcement:
        badge:
          text: "全新"
          color: primary
        text: "AI 路线图提炼功能已上线。"
        link:
          text: "了解更多"
          url: "#features"
      trust:
        stars: 5
        text: "来自 1,200 多个产品团队的评分：**4.9/5**"
    design:
      spacing:
        padding: [0, 0, 0, 0]
        margin: [0, 0, 0, 0]
      css_class: "dark"
      section_break:
        fade_bottom: "#101828"
      background:
        color: "#0a0e27"
        gradient:
          type: radial
          start: "rgba(124,58,237,0.45)"
          end: "transparent"
          position: "50% -10%"
          shape: ellipse
          size: "80% 80%"
        gradient_mesh:
          enable: true
          style: orbs
          intensity: medium
          animation: pulse
          colors: ["primary-500/25", "secondary-500/25"]
          orb_count: 2
          positions: ["top-1/3 left-1/4", "bottom-1/3 right-1/4"]
          sizes: ["w-[32rem] h-[32rem]", "w-[26rem] h-[26rem]"]
  - block: logos
    content:
      title: "深受这些企业的产品团队信赖"
      items:
        - icon: brands/github
          name: GitHub
        - icon: brands/google
          name: Google
        - icon: brands/microsoft
          name: Microsoft
        - icon: brands/nvidia
          name: NVIDIA
        - icon: brands/openai
          name: OpenAI
        - icon: brands/anthropic
          name: Anthropic
        - icon: brands/stripe
          name: Stripe
        - icon: brands/vercel
          name: Vercel
    design:
      layout: marquee
      logo_style: white
      logo_size: md
      marquee_speed: 35
      css_class: "dark bg-gray-900"
      spacing:
        padding: ["2rem", 0, "2rem", 0]

  - block: stats
    content:
      items:
        - statistic: "12k+"
          description: |
            每天收集  
            的反馈
        - statistic: "85%"
          description: |
            反馈归类耗时  
            减少
        - statistic: "3.2×"
          description: |
            路线图决策  
            更快
    design:
      layout: minimal
      numbers_gradient: true
      css_class: "bg-white dark:bg-gray-900"
      spacing:
        padding: ["3rem", 0, "3rem", 0]
  - block: steps
    id: how-it-works
    content:
      title: "从零散反馈到明确优先级"
      text: "第一周就能获得洞察，无需事先编写策略文档。"
      items:
        - title: "安装组件"
          text: "只需一行 JS 代码或使用我们的 SDK，即可自动收集应用内问卷、Slack 频道、客服工单和邮件中的反馈。"
          icon: code-bracket
        - title: "连接反馈渠道"
          text: "支持 Slack、Linear、Notion、Zendesk、Intercom、Jira 等 30 多种集成，所有反馈汇入同一个收件箱。"
          icon: link
        - title: "优先交付重要需求"
          text: "Beacon 将反馈归纳成主题，按频次和营收权重排序，并将优先级最高的主题推送到路线图。"
          icon: rocket-launch
    design:
      layout: horizontal
      marker_style: icon
      connector: none

  - block: features
    id: features
    content:
      subtitle: "为什么选择 Beacon"
      title: "让客户反馈井然有序"
      text: "Beacon 自动收集、归纳和分发反馈，省去在多个工具间来回查找的时间。"
      items:
        - name: "AI 反馈归纳"
          icon: sparkles
          description: "Beacon 将数千条零散反馈归纳成清晰的主题，按频次、时间和营收权重排序，让团队更快投入交付。"
        - name: "实时收集"
          icon: bolt
          description: "从 Slack 对话、客服工单到应用内问卷，各渠道反馈即时汇入同一个收件箱。"
        - name: "智能分群"
          icon: rectangle-group
          description: "几秒内即可按套餐、用户画像、地区或自定义属性筛选反馈。"
        - name: "路线图同步"
          icon: arrow-path
          description: "将高优先级主题直接推送到 Linear、Jira 或 Notion，并双向同步状态。"
        - name: "品牌定制组件"
          icon: paint-brush
          description: "支持自定义 CSS，可沿用产品的设计变量，让组件与产品界面保持一致。"
        - name: SOC 2 + GDPR
          icon: shield-check
          description: "从第一天起就可使用企业级安全和数据驻留功能。我们绝不会用客户数据训练模型。"
    design:
      layout: bento
      css_class: "bg-gray-50 dark:bg-gray-900/50"
  - block: comparison-table
    id: compare
    content:
      subtitle: "产品对比"
      title: "团队为什么转用 Beacon"
      text: "看看各平台在产品团队关心的功能上有何区别。"
      competitors:
        - name: Beacon
          tagline: "AI 反馈平台"
          highlight: true
          badge: "推荐"
        - name: Canny
          tagline: "反馈看板"
        - name: UserVoice
          tagline: "企业客户之声平台"
        - name: Productboard
          tagline: "产品管理套件"
      rows:
        - feature: "反馈收集"
          category: true
        - feature: "渠道覆盖"
          note: "Slack、邮件、应用内、客服"
          values: ["30+", "有限", "有限", "部分"]
        - feature: "自动收集 Slack 反馈"
          values: [true, false, false, { partial: true, note: "受限" }]
        - feature: "应用内组件"
          values: [true, true, true, true]
        - feature: "反馈分析"
          category: true
        - feature: "AI 聚类"
          values: [true, { partial: true, note: "部分支持" }, false, { partial: true, note: "部分支持" }]
          highlight: true
        - feature: "主题识别"
          values: [true, false, false, true]
        - feature: "情感分析"
          values: [true, false, true, true]
        - feature: "费用与管理"
          category: true
        - feature: "免费套餐"
          values: [true, true, false, false]
        - feature: "起步价格"
          values: ["免费", "$50/月", "$499/月", "$59/月"]
        - feature: "路线图集成"
          values: [true, { partial: true, note: "受限" }, true, true]
      cta:
        text: "免费开始"
        url: "#pricing"
        icon: hero/arrow-right
    design:
      row_striping: true
      css_class: "bg-gray-50 dark:bg-gray-900/50"

  - block: pricing
    id: pricing
    content:
      title: "简单透明的定价"
      subtitle: "免费开始，随团队成长升级，无需信用卡。"
      billing_toggle:
        enabled: true
        monthly_label: "月付"
        yearly_label: "年付"
        yearly_discount: "节省 20%"
      tiers:
        - name: "入门版"
          description: "适合刚开始系统整理反馈的早期团队。"
          price:
            monthly: "0"
            yearly: "0"
            currency: "$"
          price_note: "永久免费"
          highlight: false
          cta:
            text: "免费开始使用"
            url: "https://beacon.example.com/start"
            icon: hero/arrow-right
            style: outline
          features:
            - text: "最多 5 个席位"
              included: true
            - text: "每月 500 条反馈"
              included: true
            - text: "3 种渠道集成"
              included: true
            - text: "AI 聚类"
              included: false
            - text: "优先支持"
              included: false
        - name: "团队版"
          badge: "最受欢迎"
          description: "适合持续交付的产品团队。"
          price:
            monthly: "19"
            yearly: "15"
            currency: "$"
          price_suffix: "/席位/月"
          price_note_monthly: "按月计费"
          price_note_yearly: "按年计费"
          highlight: true
          cta:
            text: "开始免费试用"
            url: "https://beacon.example.com/start?plan=team"
            icon: hero/arrow-right
            style: primary
          features:
            - text: "席位不限"
              included: true
            - text: "每月 10,000 条反馈"
              included: true
            - text: "全部 30 多种集成"
              included: true
            - text: "AI 聚类与主题识别"
              included: true
            - text: "优先支持"
              included: false
        - name: "商业版"
          description: "提供单点登录、自定义数据驻留地区和专属支持，满足规模化运营需求。"
          price:
            monthly: "49"
            yearly: "39"
            currency: "$"
          price_suffix: "/席位/月"
          price_note_monthly: "按月计费"
          price_note_yearly: "按年计费"
          highlight: false
          cta:
            text: "开始免费试用"
            url: "https://beacon.example.com/start?plan=business"
            icon: hero/arrow-right
            style: outline
          features:
            - text: "席位不限"
              included: true
            - text: "每月 100,000 条反馈"
              included: true
            - text: "全部 30 多种集成"
              included: true
            - text: "AI 聚类与主题识别"
              included: true
            - text: "优先支持和单点登录"
              included: true

  - block: cta-image-paragraph
    id: solutions
    content:
      items:
        - title: "为快速交付的团队打造"
          text: "在客户已经使用的渠道收集反馈。安装组件并连接现有工具，第一周就能看到反馈主题。"
          feature_icon: check
          features:
            - "一行代码安装（JS 代码片段或 SDK）"
            - "开箱即用的 30 多种集成"
            - "即刻使用 AI 归纳反馈"
          image: makers-shipping.jpg
          button:
            text: "免费开始"
            url: "#pricing"
        - title: "深受产品和客服团队喜爱"
          text: "让产品、客服和工程团队协同工作。Beacon 将分散的反馈汇总为各团队可共享的数据依据。"
          feature_icon: bolt
          features:
            - "同步 Slack、Zendesk、Intercom 和 Linear"
            - "自定义角色、审计日志和单点登录"
            - "双向同步路线图状态"
          image: teams-collaboration.jpg
          button:
            text: "预约演示"
            url: "https://beacon.example.com/demo"
    design:
      css_class: "bg-gray-100 dark:bg-gray-900"
  - block: testimonials
    content:
      title: ""
      text: ""
      items:
        - name: "Maya Chen"
          role: "Loop 产品负责人"
          image: "testimonial-1.jpg"
          text: "我们以前要在五个工具里整理反馈。Beacon 帮我们把所有反馈按主题归类，产品路线图终于能反映用户真正的需求了。"
    design:
      spacing:
        padding: ["6rem", 0, 0, 0]

  - block: faq
    id: faq
    content:
      title: "常见问题"
      subtitle: "开始使用前，你可能想了解这些信息。"
      items:
        - question: "我的数据存放在哪里？"
          answer: |
            默认存放在 AWS `us-east-1` 区域，商业版支持将数据存放在欧盟或亚太地区。Beacon 已通过 SOC 2 Type II 认证并符合 GDPR 要求。我们绝不会用你的客户数据训练模型。
        - question: "Beacon 支持集成哪些工具？"
          answer: |
            支持 30 多种集成，包括 Slack、Linear、Notion、Zendesk、Intercom、Jira 和 HubSpot。找不到你用的工具？用 Webhooks API，5 分钟就能接入。
        - question: "AI 聚类是怎样工作的？"
          answer: |
            Beacon 将每条反馈转换为向量，按语义相似度归类，再按频次、时间和营收权重排序。安装几分钟后，你就能直接查看归纳后的主题。
        - question: "可以从 Canny 或 UserVoice 迁移吗？"
          answer: |
            可以。使用 CSV 或 API 密钥即可导入，并保留投票人与评论记录。大多数团队 10 分钟内就能完成，商业版用户可由我们代为迁移。
        - question: "免费套餐有哪些限制？"
          answer: |
            最多支持 5 个席位，每月可收集 500 条反馈，包含核心收集和归类功能。免费套餐没有有效期限制。
        - question: "你们提供服务级别协议（SLA）吗？"
          answer: |
            团队版和商业版提供 99.9% 可用率承诺，并提供公开状态页、实时故障通知和事后复盘报告。

  - block: cta-card
    content:
      title: "让真实的客户需求指导产品交付"
      text: "少于 5 个席位的团队可免费使用，无需信用卡，也没有时间限制。"
      button:
        text: "免费开始"
        url: "#pricing"
    design:
      section_break:
        fade_top: "#ffffff"
      card:
        css_class: "bg-gradient-to-br from-primary-500 via-primary-600 to-secondary-600 text-white shadow-2xl"
        css_style: ""
---
