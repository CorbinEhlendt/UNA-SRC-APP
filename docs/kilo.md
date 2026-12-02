# UNA SRC App

## Links

**Production app:** [corbin.barrycumbie.com](https://corbin.barrycumbie.com)

**Final release:** [github.com/CorbinEhlendt/UNA-SRC-APP](https://github.com/CorbinEhlendt/UNA-SRC-APP)

## Capabilities

- External API 
- AI inside the app
- QR code check-in

## Important Decisions

- **Choosing which AI model to go with.** We weighed the different options and went with Google's Gemini through the `@google/genai` SDK on the free tier. The trade-off is speed and reliability (see Known Issues).
- **Safety guardrails in the AI instructions.** The assistant is told not to focus on weight loss, calories, or appearance, not to suggest extreme or unsafe exercise, and not to give medical advice. If a student mentions pain or injury, it points them to a healthcare professional or SRC staff.
- **No accounts for the first version.** Check-ins use an anonymous cookie instead of a login, so there is nothing to sign up for. One cookie is shared by the QR scan and the website button, which is what prevents duplicate check-ins.
- **Check-ins expire after 60 minutes.** MongoDB automatically removes each check-in after an hour, so the busy meter reflects who is likely in the building now. The meter has three levels based on the number of active check-ins: not busy (10 or fewer), getting busy (up to 25), and very busy (over 25).

## What changed after JULIETT

- **Better AI formatting:** Implemented [zero-md](https://github.com/zerodevx/zero-md) so the AI's output looks cleaner and easier to read.
- **More specific workout plans:** Updated the AI instructions so plans come with the actual exercises included. You no longer need to ask the chatbot separately.
- **QR code check-in fix:** Prevented duplicate check-ins, such as scanning the QR code and then also clicking the check-in button on the website.

## Known Issues

- The AI model is slow since it is a free option. The results may take minutes to generate, or the model may fail.
- The busy meter is an estimate. Check-ins aren't verified by location and there is no check-out. Anyone with the QR link can check in from anywhere, and someone who leaves early still counts for the full 60 minutes. Clearing cookies or switching browsers can also count one person twice.
- The AI doesn't know what the SRC actually offers. It isn't given the SRC's real equipment, classes, or hours, so a plan may include exercises or equipment the gym doesn't have.

## Next Steps

- Make users log in and have accounts to save their data.
- Incorporate the SRC as a whole and not just the gym.
- Give the AI the known equipment that is in the gym.
- Community Board: allow users to have somewhere to communicate with each other and find workout buddies.
- Have a calendar of some sort to show users events and classes going on in the SRC.

## Individual Reports

- Corbin - [Individual Reflection](https://gist.github.com/CorbinEhlendt/9b72a8e673f5e96f6a657946f6e8571c)
- Carson - [Individual Reflection](https://gist.github.com/carsonkerr/179ee03ea01197da8adbcdaa54a6f559)
