
## [Interaction Hook]

You can hook into conversation interaction to run additional functions based on the conversation result. You can use `InteractionHook` function to achieve this. All the information about a conversation is fed to the `InteractionHook` function.
```cs
public static void InteractionHook(Pawn initiator, Pawn recipient, Topic convoTopic, float alignment, float initOpinionOffset, float reciOpinionOffset)
```

Below is an example from the Intimacy integration code.

```cs
[HarmonyPatch(typeof(InteractionWorker_StartConversation), nameof(InteractionWorker_StartConversation.InteractionHook))]
public class Intimacy_StartConversation_InteractionHookPatch
{
    private static void TryGainIntimacy(Pawn pawn, float amount)
    {
        (pawn.needs?.TryGetNeed<Need_Intimacy>())?.GainSocialIntimacy(amount);
    }

    public static bool Prefix(Pawn initiator, Pawn recipient, float initOpinionOffset, float reciOpinionOffset)
    {
        if (initOpinionOffset > 0)
        {
            TryGainIntimacy(initiator, 0.01f);
        }
        if (reciOpinionOffset > 0)
        {
            TryGainIntimacy(recipient, 0.01f);
        }
        return true;

    }
}
```

The code above hooks into `InteractionHook` code to apply `TryGainIntimacy` functino to `initiator` and `recipient` based on the opinion offset evaluated by the conversation. 