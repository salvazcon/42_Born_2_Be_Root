# Born_2_be_root - 11/10/2022

!# Just the Born_2_be_root :)

Documentacion - https://drive.google.com/drive/folders/1W3xtPNuVMlD9KfL1pCW4qMHRBYVVNFG8?usp=share_link


"""
make_test_scenarios.py

Generates one scenario per test case for the NDAS Simulator, from the ranges of the ICD table (DFCI_Messages sheet).
Each scenario sends, from the RWR function, the Discovery plus ONE message under test with every field at its nominal
value except the field being tested. Run it from the Simulator folder:

    python tools/make_test_scenarios.py            -> writes scenarios/tests/<Message>/*.json and scenarios/tests/INDEX.md

Values are raw integers (what goes in the message), not engineering units. The comment of each case gives the
engineering value when the scale is known from the ICD range (e.g. int16 with range -1..1-2^-15 semicircles: LSB 2^-15).
Cases marked INVALID are inside the ctypes type but outside the ICD range: the receiver should reject or flag them.
"""
import json
import shutil
from pathlib import Path

OUT = Path(__file__).resolve().parent.parent / "scenarios" / "tests"
FUNCTION = "RWR"
U8, U16, U32 = 255, 65535, 4294967295
I16_MIN, I16_MAX, I32_MIN, I32_MAX = -32768, 32767, -2147483648, 2147483647


def full_signed16(unit: str):
    return [(I16_MIN, f"min (-1 {unit})"), (0, "zero"), (I16_MAX, f"max (1-2^-15 {unit})")]


def full_signed32(desc_min: str, desc_max: str):
    return [(I32_MIN, f"min ({desc_min})"), (0, "zero"), (I32_MAX, f"max ({desc_max})")]


def bits(n_bits: int):
    return [(0, "no bit set")] + [(1 << b, f"only bit {b}") for b in range(n_bits)]


def rng(lo, hi, note_lo="min", note_hi="max", invalid=()):
    cases = [(lo, note_lo), (hi, note_hi)]
    cases += [(v, f"INVALID: outside ICD range {lo}..{hi}") for v in invalid]
    return cases


SEMI = "semicircles"
# message -> (nominal values, {field: [(raw value, comment), ...]})
MESSAGES = {
    "DiscoveryMessage": (
        {"validity": 1, "addr": "127.0.0.1", "data_loader": 0, "last_BIT_ts": 1, "status": 1, "mode": 1},
        {
            "validity": [(0, "invalid (0)"), (1, "valid (1)")],
            "data_loader": [(0, "not a DataLoader"), (1, "primary DL"), (2, "secondary DL"), (255, "max rank")],
            "last_BIT_ts": rng(0, U32, "0", "max (~136 years)"),
            "status": [(v, t) for v, t in ((1, "Full Operational"), (2, "Fully Op. maintenance required"),
                                           (3, "Degraded due to fault"), (4, "Degraded due to operational mode"),
                                           (5, "Non-Operational due to mode"), (6, "Fail"))]
                      + [(0, "INVALID: outside ICD range 1..6"), (7, "INVALID: outside ICD range 1..6")],
            "mode": rng(0, U16),
        }),
    "BlendedNavigationMessage": (
        {"validity": U16, "latitude": 0, "longitude": 0, "horiz_err": 0, "vert_err": 0, "MSL_altitude": 0,
         "vel_x": 0, "vel_y": 0, "vel_z": 0, "platform_true_heading": 0,
         "lat_lon_ts": 0, "altitude_ts": 0, "vel_ts": 0, "heading_ts": 0},
        {
            "validity": [(0, "no bit valid"), (U16, "all bits valid")],
            "latitude": [(-2 ** 30, "min (-0.5 semicircles, 90S)"), (0, "equator"), (2 ** 30, "max (0.5 semicircles, 90N)"),
                         (-2 ** 30 - 1, "INVALID: below -0.5 semicircles"), (2 ** 30 + 1, "INVALID: above 0.5 semicircles")],
            "longitude": full_signed32("-1 semicircle, 180W", "1-2^-31 semicircles, ~180E"),
            "horiz_err": rng(0, U16, "0", "max (32767.5)"),
            "vert_err": rng(0, U16, "0", "max (32767.5)"),
            "MSL_altitude": full_signed32("-25000", "~25000"),
            "vel_x": full_signed32("-2048", "2048-2^-20"),
            "vel_y": full_signed32("-2048", "2048-2^-20"),
            "vel_z": full_signed32("-2048", "2048-2^-20"),
            "platform_true_heading": full_signed16(SEMI),
            "lat_lon_ts": rng(0, U8), "altitude_ts": rng(0, U8), "vel_ts": rng(0, U8), "heading_ts": rng(0, U8),
        }),
    "RealTimeNavigationMessage": (
        {"validity": U32, **{f: 0 for f in (
            "INS_lat", "INS_lon", "INS_MSL", "INS_horiz_err", "INS_vert_err", "height_above_gnd", "INS_vel_x",
            "INS_vel_y", "INS_vel_z", "INS_platform_az", "INS_platform_roll", "INS_platform_pitch", "INS_pitch_err",
            "INS_roll_err", "INS_az_err", "INS_az_rate", "INS_roll_rate", "INS_pitch_rate", "INS_accel_x",
            "INS_accel_y", "INS_accel_z", "INS_lat_lon_ts", "INS_MLS_ts", "INS_vel_ts", "INS_az_roll_pitch_ts",
            "INS_heading_ts", "INS_rates_ts", "INS_accel_ts")}},
        {
            "validity": [(0, "no bit valid"), (U32, "all bits valid")],
            "INS_lat": [(-2 ** 30, "min (-0.5 semicircles)"), (0, "equator"), (2 ** 30, "max (0.5 semicircles)"),
                        (2 ** 30 + 1, "INVALID: above 0.5 semicircles")],
            "INS_lon": full_signed32("-1 semicircle", "1-2^-31 semicircles"),
            "INS_MSL": full_signed32("-25000", "~25000"),
            "INS_horiz_err": rng(0, U16, "0", "max (32767.5)"),
            "INS_vert_err": rng(0, U16, "0", "max (32767.5)"),
            "height_above_gnd": [(I16_MIN, "min (-25000)"), (0, "zero"), (I16_MAX, "max (~25000)")],
            **{f: full_signed32("-2048", "2048-2^-20") for f in ("INS_vel_x", "INS_vel_y", "INS_vel_z")},
            **{f: full_signed16(SEMI) for f in ("INS_platform_az", "INS_platform_roll", "INS_platform_pitch")},
            # ICD: signed -1..1-2^-15, but the class field is c_uint16: raw 0..65535 tested
            **{f: rng(0, U16, "0", "max raw (class is uint16, ICD says signed)")
               for f in ("INS_pitch_err", "INS_roll_err", "INS_az_err")},
            **{f: [(I16_MIN, "min (-4)"), (0, "zero"), (I16_MAX, "max (4-2^-13)")]
               for f in ("INS_az_rate", "INS_roll_rate", "INS_pitch_rate")},
            **{f: [(I16_MIN, "min (-512)"), (0, "zero"), (I16_MAX, "max (~512)")]
               for f in ("INS_accel_x", "INS_accel_y", "INS_accel_z")},
            **{f: rng(0, U8) for f in ("INS_lat_lon_ts", "INS_MLS_ts", "INS_vel_ts", "INS_az_roll_pitch_ts",
                                        "INS_heading_ts", "INS_rates_ts", "INS_accel_ts")},
        }),
    "PureGNSSMessage": (
        {"validity": U16, **{f: 0 for f in (
            "GNSS_lat", "GNSS_lon", "GNSS_altitude", "GNSS_north_vel", "GNSS_east_vel", "GNSS_down_vel",
            "GNSS_altitude_diff", "GNSS_lon_diff", "GNSS_lat_lon_ts", "GNSS_vel_ts", "GNSS_altitude_ts",
            "GNSS_horiz_err", "GNSS_vert_err", "GNSS_horiz_vel_err", "GNSS_vert_vel_err")}},
        {
            "validity": [(0, "no bit valid"), (U16, "all bits valid")],
            "GNSS_lat": [(-2 ** 30, "min (-0.5 semicircles)"), (0, "equator"), (2 ** 30, "max (0.5 semicircles)"),
                         (2 ** 30 + 1, "INVALID: above 0.5 semicircles")],
            "GNSS_lon": full_signed32("-1 semicircle", "1-2^-31 semicircles"),
            "GNSS_altitude": [(I16_MIN, "min (-25000)"), (0, "zero"), (I16_MAX, "max (~25000, resolution ~0.763 m)")],
            **{f: [(I16_MIN, "min (-2048)"), (0, "zero"), (I16_MAX, "max (2047.9375)")]
               for f in ("GNSS_north_vel", "GNSS_east_vel", "GNSS_down_vel")},
            "GNSS_altitude_diff": [(I16_MIN, "min (-25000)"), (0, "zero"), (I16_MAX, "max (~25000)")],
            "GNSS_lon_diff": [(I16_MIN, "min raw (not in the ICD table)"), (0, "zero"), (I16_MAX, "max raw")],
            **{f: rng(0, U8) for f in ("GNSS_lat_lon_ts", "GNSS_vel_ts", "GNSS_altitude_ts")},
            "GNSS_horiz_err": rng(0, U16, "0", "max (32767.5)"),
            "GNSS_vert_err": rng(0, U16, "0", "max (32767.5)"),
            "GNSS_horiz_vel_err": rng(0, U16, "0", "max (3276.75)"),
            "GNSS_vert_vel_err": rng(0, U16, "0", "max (3276.75)"),
        }),
    "PlatformData": (
        {"validity": U32},
        {"validity": [(0, "no bit valid"), (U32, "all bits valid")]}),
    # Nominal = the track of test_FEL_mcast_tx.py that shows the SAM threat (range_miss_dist not readable there: 1000)
    "TrackReportMessage": (
        {"validity": U32, "URN": 1, "track_type": 1, "track_status": 1, "FID_fusion_ref": 0, "URN_fusion_ref": 0,
         "track_id": 1, "track_id_conf": 99, "threat_conf": 99, "threat_platform_conf": 1, "frame_of_ref": 0,
         "priority": 200, "max_time_validity": 0, "azimuth": 30, "elevation": -60, "azimuth_rate": 2,
         "elevation_rate": 1, "azimuth_err": 0, "elevation_err": 0, "azimuth_rate_err": 0, "elevation_rate_err": 0,
         "range_miss_dist": 1000, "range_miss_dist_err": 0, "smooth_res_ms": 0, "track_age": 0, "tt_intercept": 0,
         "tt_intercept_conf": 0, "sensors_used": 1},
        {
            "validity": [(0, "no bit valid"), (U32, "all bits valid")],
            "URN": rng(1, U32, invalid=(0,)),
            "track_type": bits(16),
            "track_status": bits(8),
            "FID_fusion_ref": rng(1, U8, invalid=(0,)),
            "URN_fusion_ref": rng(1, U32, invalid=(0,)),
            "track_id": rng(1, U16, invalid=(0,)),
            "track_id_conf": [(0, "0% (default)"), (50, "50%"), (100, "100%"), (101, "INVALID: above 100%")],
            "threat_conf": [(0, "0% (default)"), (50, "50%"), (100, "100%"), (101, "INVALID: above 100%")],
            "threat_platform_conf": [(0, "0%"), (50, "50%"), (100, "100%"), (101, "INVALID: above 100%")],
            "frame_of_ref": [(0, "Platform (default)"), (1, "Wander"), (2, "Geodetic"), (3, "INVALID: ENUM 0..2")],
            "priority": [(1, "highest priority"), (100, "medium"), (255, "lowest"), (0, "INVALID: ICD range 1..255")],
            "max_time_validity": rng(1, U8, "min (0.5 ms)", "max (127.5 ms)", invalid=(0,)),
            "azimuth": [(I16_MIN, "-180 deg (behind)"), (-16384, "-90 deg (left)"), (0, "0 deg (nose)"),
                        (16384, "+90 deg (right)"), (I16_MAX, "~+180 deg (behind)")],
            "elevation": [(-16384, "min (-0.5 semicircles, -90 deg)"), (0, "0 deg"), (16384, "max (+90 deg)"),
                          (16385, "INVALID: above 0.5 semicircles")],
            "azimuth_rate": [(I16_MIN, "min (-8)"), (0, "zero"), (I16_MAX, "max (8)")],
            "elevation_rate": [(I16_MIN, "min (-8)"), (0, "zero"), (I16_MAX, "max (8)")],
            "azimuth_err": [(-16384, "min (-0.5)"), (0, "zero"), (16384, "max (0.5)"), (16385, "INVALID: above 0.5")],
            "elevation_err": [(-8192, "min (-0.25)"), (0, "zero"), (8192, "max (0.25)"), (8193, "INVALID: above 0.25")],
            "azimuth_rate_err": [(I16_MIN, "min (-8)"), (0, "zero"), (I16_MAX, "max (8)")],
            "elevation_rate_err": [(I16_MIN, "min (-8)"), (0, "zero"), (I16_MAX, "max (8)")],
            "range_miss_dist": [(0, "0"), (1000, "1000"), (5000, "5000"), (10000, "max (10000)"),
                                (10001, "INVALID: above 10000")],
            "range_miss_dist_err": rng(0, 10000, invalid=(10001,)),
            # ICD max 12000000 (12 s in us?) but the class field is c_uint16
            "smooth_res_ms": rng(0, U16, "0", "max raw (class is uint16, ICD max 12000000)"),
            "track_age": rng(0, 300, "0 s", "300 s", invalid=(301,)),
            "tt_intercept": rng(0, 300, "0 s", "300 s", invalid=(301,)),
            "tt_intercept_conf": [(0, "0% unknown"), (100, "100%"), (101, "INVALID: above 100%")],
            "sensors_used": [(0, "0 sensors"), (1, "1 sensor"), (2, "2 sensors")],
        }),
    "ThreatTrajectoryMessage": (
        {"validity": U8, "URN": 1, "frame_of_ref": 0, "dir_vector_x": 0, "dir_vector_y": 0, "dir_vector_z": 0,
         "dir_vector_err": 0, "track_motion_status": 0, "track_heading": 0, "track_speed": 0, "track_rate": 0},
        {
            "validity": [(0, "no bit valid"), (U8, "all bits valid")],
            "URN": rng(1, U32, invalid=(0,)),
            "frame_of_ref": [(0, "Platform (default)"), (1, "Wander"), (2, "Geodetic"), (3, "INVALID: ENUM 0..2")],
            **{f: full_signed16("") for f in ("dir_vector_x", "dir_vector_y", "dir_vector_z")},
            "dir_vector_err": [(-512, "min (-0.5)"), (0, "zero"), (511, "max (0.5-2^-10)"),
                               (512, "INVALID: above 0.5-2^-10")],
            "track_motion_status": [(0, "Unknown"), (1, "Stationary"), (2, "Moving"), (3, "INVALID: ENUM 0..2")],
            "track_heading": full_signed16(SEMI),
            "track_speed": rng(0, U16, "0 m/s", "max (16383.75 m/s)"),
            "track_rate": [(I16_MIN, "min (-16384)"), (0, "zero"), (I16_MAX, "max (16383.5)")],
        }),
}


def scenario(msg: str, values: dict, title: str, description: str) -> dict:
    messages = {msg: [values]}
    mcast = ["DiscoveryMessage"] if msg == "DiscoveryMessage" else ["DiscoveryMessage", msg]
    return {"name": title, "description": description,
            "functions": {FUNCTION: {"start": True, "mcast_messages": mcast, "messages": messages}}}


def main():
    if OUT.exists():
        shutil.rmtree(OUT)
    index = ["# Test scenarios", "",
             f"Generated by tools/make_test_scenarios.py. Every scenario configures {FUNCTION} with its Discovery "
             "and one message: all fields nominal except the one in the file name.", ""]
    total = 0
    for msg, (nominal, cases) in MESSAGES.items():
        folder = OUT / msg
        folder.mkdir(parents=True)
        index += [f"## {msg}", "", "| File | Field | Raw value | Meaning |", "|---|---|---|---|"]
        n = 0
        files = [("000_nominal", "nominal", "", "all fields nominal", nominal)]
        for field, values in cases.items():
            for value, comment in values:
                n += 1
                tag = "INVALID_" if comment.startswith("INVALID") else ""
                files.append((f"{n:03d}_{tag}{field}_{value}".replace("-", "m"), field, value, comment,
                              {**nominal, field: value}))
        for stem, field, value, comment, values in files:
            title = f"{msg} {field}={value}" if field != "nominal" else f"{msg} nominal"
            data = scenario(msg, values, title, comment)
            (folder / f"{stem}.json").write_text(json.dumps(data, indent=4, ensure_ascii=False) + "\n", "utf-8")
            index.append(f"| {msg}/{stem}.json | {field} | {value} | {comment} |")
        index.append("")
        total += len(files)
    (OUT / "INDEX.md").write_text("\n".join(index), "utf-8")
    print(f"{total} scenarios written to {OUT}")


if __name__ == "__main__":
    main()
