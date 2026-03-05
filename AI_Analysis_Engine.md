# AI_Analysis_Engine.md - Vision & LiDAR Logic

# [1. The LiDAR Gate]
# (Comment: Logic to block low-quality data entry)
# - Detection: Check WebGL/Device capabilities for depth-sensing hardware.
# - UI: Show 'Sensor Missing' modal in Hebrew if hardware is incompatible.

# [2. Gemini-3-Flash Integration]
# (Comment: Advanced Prompt Engineering for Market Accuracy)
# - Task: analyzeApartmentImages()
# - Logic: Extract defects and map to Hebrew categories (Mold, Cracks, etc.).
# - Market Specialist Input: Calculate 'ScoreImpact' based on repair costs in Israel.

# [3. Analysis Schema]
# - score: 0-100 (Property Grade)
# - defects: Array of { id, type, severity, recommendation, marketImpact }
# - fairnessStatement: Balanced legal/ethical summary in Hebrew.

# [4. SmartCamera Real-time Evaluation]
# - Function: analyzeFrameQuality()
# - Feedback: Provide Hebrew toast notifications (e.g., "קרוב מדי", "תאורה חלשה").