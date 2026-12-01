# anlayse long data
dat <- read.csv("H:/Downloads/OR_plot_ready(LongFormat).csv", 
                fileEncoding = "latin1", stringsAsFactors = FALSE)
dat$Timepoint <- factor(dat$Timepoint, levels = c("Baseline","4 months","12 months","3-5 years"))
dat$Model <- factor(dat$Model, levels = c("A", "B"))
pd <- position_dodge(width = 0.5)


library(ggplot2)
ggplot(dat, aes(x = OR, y = Group, colour = Model)) +
  geom_vline(xintercept = 1, linetype = "dashed", colour = "grey50") +
  geom_point( position = position_dodge(width = 0.5), size = 2) +
  geom_errorbarh( aes(xmin = LowerCI, xmax = UpperCI), position = position_dodge(width = 0.5), height = 0.2) +
  facet_wrap(~ Timepoint, nrow = 1) +
  scale_colour_manual(name = NULL, values = c("A" = "#F8766D", "B" = "#00BFC4"),
    labels = c(title = NULL, "A" = "Model A: Adjusted for age, sex, income and education",
      "B" = "Model B: Adjusted for age, sex, income, education and IMD")) +
  labs(x = "Odds ratio (95% CI)", y = NULL) +
  theme_bw() +
  theme(axis.ticks.y = element_blank(),  # remove tick marks
    legend.position = "bottom",
    legend.title = element_text(face = "bold"))

ggsave("H:/Downloads/OR_plot_ready(LongFormat).png", width = 8, height = 4, dpi = 300)

