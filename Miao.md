![68747470733a2f2f6d656469612e67697068792e636f6d2f6d656469612f76464b716e43644c504e4f4b632f67697068792e676966](https://github.com/james-bern/website/assets/5091875/8a6f65e5-8b4c-451a-b69d-0c458f3cd1ed)


### thu nov 23 2023
* **lines:** 886
* **newstuff:** jump, auto-fire, pick up cat
* **nextblog:** hands are able to kill you
* **thoughts:** i don't think the notion of things having a fill color and an outline color is necessary; instead `is_killer`, `is_platform` sounds good (no aesthetics for now)--platform could be fill at lower alpha, killer could be outline at full alpha; to pull off the (red) killer hands, we may want to go with child objects; this will complicate the entity system, but it seems perhaps unavoidable given where we want to go
* **forlater:** i feel like the timings of everything are going to be the actual hard part of the editor/dev (how do we get everything synced up all perfect?--code hot loading may actually make sense 🙈); red and blue platforms coming up from bottom, recording gifs for blog (needs to be SO EASY)

#### shiva level
<img width="256" alt="image" src="https://github.com/james-bern/website/assets/5091875/bffcea81-3cd1-471e-9153-1c94d32f9dda">

### before blog
* **newstuff:** editor with copy and paste; prefabs; a code flow for levels that i like; ???
* **thoughts:** really digging casey's zero is initialization; reallllly digging leaving all the art (except maybe the most programmery of programmer art) until after the game is complete

#### i'm pretty happy with how levels can be prototyped and mix/match code/WAD
<img width="512" alt="image" src="https://github.com/james-bern/website/assets/5091875/ff1f49e6-fcc5-4437-b8c8-6fa12e896202">

```c++
                    LEVEL { // KITCHEN SINK
                        Thing *hand = Acquire_Or_Recover_Slot__SETS_PERSISTENT_TO_TRUE();
                        Thing *head = Find_Live_Thing_By_Unique_ID(1);
                        int &numberOfHandKills             = Integer__MUST_BE_SAME_ORDER_EVERY_TIME();
                        int &numberOfFramesSinceHandKilled = Integer__MUST_BE_SAME_ORDER_EVERY_TIME();
                        RESET {
                            Thing *fly = _Acquire_Slot__MUST_BE_IMMEIDATELY_SET_LIVE_OR_PERSISTENT_OR_WAD_TO_TRUE();
                            fly->is_live = true;
                            fly->size = V2(4.0);
                            fly->color = GREEN;
                            fly->s = V2(-5.0, 15.0);
                            fly->v = V2(0.1, 0.1);
                            fly->update_group = UPDATE_GROUP_BULLET;
                        } WIN_CONDITION__FORNOW_NOT_REALLY_A_CASE(!head) {
                        } UPDATE {
                            { // hand
                                if (!hand->is_live) {
                                    ++numberOfFramesSinceHandKilled;
                                    if (numberOfFramesSinceHandKilled > 60) {
                                        numberOfFramesSinceHandKilled = 0;

                                        Instantiate_Prefab_Into_Persistent_Slot__MAY_SET_PERSISTENT_TO_FALSE(hand, 2);
                                        if (IS_ODD(numberOfHandKills++)) {
                                            hand->x *= -1;
                                            hand->flip_x();
                                        }
                                    }
                                } else {
                                    hand->s += 0.3 * normalized(lucy->s - hand->s);
                                }
                                // if (hand->frames_since_hit < 8) hand->x += 0.1;
                                // hand->SHIVA_UPDATE();
                            }

                            { // head
                                head->x = 10.0 * sin(level->frame_index / 60.0);
                                // head->SHIVA_UPDATE();
                            }

                            { // rain
                                if (IS_DIVISIBLE_BY(level->frame_index, 113)) {
                                    Thing *bullet = Instantiate_Prefab(3);
                                    bullet->max_age = 512;
                                    bullet->update_group = UPDATE_GROUP_BULLET;
                                    bullet->x = SGN(lucy->x) * 6.0;
                                    bullet->v = { 0.0, -0.5 };
                                }
                            }

                            _for_each_(thing) {
                                if (!thing->is_live) continue;
                                if (thing->update_group == 1) {
                                    thing->s += 0.1 * normalized(miao->s - thing->s);
                                }
                            }
                        }
                    }
```

#### this "entity system" seems to support everything i want
```c++
struct Thing {
    // entity system flags
    bool is_prefab;
    bool is_instance; // shallow copy (so far just used in game -- Nov 21)
    bool is_live;
    bool is_persistent; // even after death 
    bool is_WAD; // includes lucy and miao (so far just used in editor -- Nov 21)
    int ID;
```